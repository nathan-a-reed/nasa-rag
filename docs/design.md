# Design

Status: proposed. The decisions behind this design are recorded in [`docs/adr/`](adr/). The product scope is set by the [NASA RAG product brief](https://nathan-a-reed.atlassian.net/wiki/spaces/ENG/pages/1703938).

## Purpose

A signed-in user pastes a C function. The app reports each published NASA coding rule the code breaks, with the affected lines, an explanation, and a citation of the rule and its source document. When no indexed rule applies, the review says so.

The first release reviews against the Power of 10 rules and the JPL Institutional Coding Standard for C. Question answering over the same rules and user-supplied documents come later and reuse the rule index.

## Scope

### First release

| Feature | Behavior |
|---|---|
| Accounts | Public sign-up with email verification through Cognito managed login. Users can delete their account and all of its data. |
| Submit a review | Paste C source up to 300 lines and 12,000 characters. One review runs at a time per user. |
| Review result | Findings ordered by line. Each finding has the rule ID and title, a short quote of the rule, the source document with section and page, a link to the source, the line range, an explanation, and a suggested change. The result also lists the rules that were checked and not found to be broken. |
| Review history | Most recent first. Reopen or delete a review. Reviews are deleted automatically after 30 days. |
| Usage | Remaining reviews for the day and month, with reset times. When an app-wide cap or the kill switch stops reviews, the app says the demo is paused; sign-in and history keep working. |
| About | What the app does, the indexed documents and their sources, and a statement that the project is independent and not affiliated with or endorsed by NASA. |

### Later

- Question answering over the rule index, with cited answers.
- User-supplied rule documents, isolated per user and subject to quotas.
- Choosing documents or JPL levels of compliance for a review.
- Reviewing several files or a whole translation unit.
- Exporting findings (for example SARIF).
- An admin usage view. Until then, a script reads usage and changes limits.

### Not in scope

- Official interpretation of NASA requirements.
- Paid standards such as MISRA C, and documents not cleared for public release.
- Compiling or executing submitted code.

## Architecture

```mermaid
flowchart LR
  Browser -- sign-in --> Cognito[Cognito managed login]
  Browser -- static assets --> CloudFront --> SiteBucket[(Site bucket)]
  Browser -- JWT --> API[API Gateway REST API]
  WAF[AWS WAF] -.- API
  WAF -.- Cognito
  API --> ApiFn[api function]
  ApiFn <--> Table[(DynamoDB table)]
  ApiFn -- async invoke --> Worker[run_review function]
  Worker -- on failure --> FailFn[fail_review function]
  Worker --> Guardrail[Bedrock Guardrails]
  Worker --> KB[Bedrock knowledge base]
  KB --> Vectors[(S3 Vectors index)]
  Worker --> Claude[Claude on Bedrock]
  Worker <--> Table
  FailFn --> Table
  CorpusBucket[(Corpus bucket)] -- ingestion --> KB
  Worker -- rule catalog --> CorpusBucket
```

### How a review runs

1. The browser sends `POST /reviews` with the user's Cognito access token. API Gateway validates the token.
2. The `api` function validates the input, then, in one DynamoDB transaction, checks the kill switch, the app-wide spend caps, the user's allowance, and that no other review is in flight, and reserves the review's maximum cost. It stores the review as `queued` and invokes `run_review` asynchronously. It returns `202` with the review ID.
3. The browser polls `GET /reviews/{id}` every two seconds until the review completes or fails.
4. `run_review` marks the review `running` and:
   1. Screens the submitted code with a Bedrock guardrail for prompt attacks and harmful content.
   2. Asks a small model to describe, in up to eight short phrases, the constructs and behaviors in the code that coding rules govern, such as recursion, dynamic allocation, or a loop bound that depends on input.
   3. Retrieves the top five rules for each phrase from the knowledge base and merges them into at most 20 distinct rules.
   4. Sends the numbered code and the retrieved rules to the review model, which returns findings in a fixed schema through structured outputs.
   5. Validates the findings: each rule ID must be one of the retrieved rules and each line range must fall inside the code. Invalid findings are dropped and counted.
   6. Attaches rule titles, quotes, and source links from the rule catalog, never from model output, so a citation cannot be invented.
   7. Saves the result and replaces the reservation with the actual cost.
5. If `run_review` fails or times out, Lambda sends the event to `fail_review`, which marks the review `failed` and releases the reservation.

[ADR 0001](adr/0001-review-pipeline-on-lambda.md) explains the pipeline and why it is not an agent; [ADR 0002](adr/0002-rule-retrieval-with-a-knowledge-base.md) covers retrieval.

### Rule corpus

- Each rule is one passage: the rule text, its rationale where the source gives one, and an "applies to" line of constructs written for this project (for example `goto, setjmp, longjmp`). The knowledge base data source uses no chunking, so a passage is always exactly one rule.
- Each passage has a metadata file with `rule_id`, `document_id`, `level` (JPL level of compliance, where one applies), `section`, and `page`. Rule IDs take the form `P10-01` to `P10-10` and `JPL-01` onward, and the catalog records where a JPL rule restates a Power of 10 rule.
- `corpus/manifest.yaml` in the repository lists every document and rule with its metadata and source URL. Whether rule text may be committed to this public repository depends on each document's usage terms; until they are confirmed, the passage files are kept outside the repository and uploaded by `scripts/upload-corpus`.
- The upload script writes the passages and `catalog.json` to a new corpus version prefix in the versioned corpus bucket, then starts a knowledge base ingestion job. Each review records the corpus version it used.

### Models

| Step | Candidates | Notes |
|---|---|---|
| Query planning | Claude Haiku 5.5 | Short structured output. |
| Review | Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5 | Chosen by the evaluation. Starts with Claude Opus 5.5 at low effort. |
| Embeddings | Amazon Titan Text Embeddings V2, 1,024 dimensions | One-time cost per ingestion. |

- Models are called through the Anthropic SDK's Bedrock Mantle client ([ADR 0003](adr/0003-anthropic-sdk-for-bedrock.md)). Model IDs, effort, and `max_tokens` are configuration, not code.
- Claude Opus 5.5 and Claude Sonnet 5.5 reject forced tool choice, so the review uses structured outputs.
- A `refusal` stop reason fails the review with a message that the code could not be reviewed.
- The system prompt and instructions come first and are cached; the code and the retrieved rules follow.

## Interfaces

### API

A REST API at `api.<app domain>` with a Cognito user pool authorizer on every route. The default `execute-api` endpoint is disabled. CORS allows only the app's origin.

| Method and path | Purpose | Responses |
|---|---|---|
| `POST /reviews` | Submit code | `202` with `reviewId`; `400` invalid input; `409` a review is already running; `429` allowance used, with the reset time; `503` demo paused |
| `GET /reviews/{id}` | Status and result | `200`; `404` when the review does not exist or belongs to someone else |
| `GET /reviews` | History, newest first, paginated | `200` with `items` and `nextCursor` |
| `DELETE /reviews/{id}` | Delete a review | `204`; `404` |
| `GET /me` | Allowance and demo status | `200` |
| `DELETE /me` | Delete the account and its data | `204` |

The user ID is the Cognito `sub` claim from the validated token, never a request field. Request and response bodies are Pydantic models in `functions/src/shared/`, and the web client's types are generated from their JSON Schema.

### Review result

```json
{
  "reviewId": "01JF3Z6Q8W5T2M9V4X7C1B0N3K",
  "status": "complete",
  "createdAt": "2026-11-29T15:04:05Z",
  "lineCount": 42,
  "findings": [
    {
      "ruleId": "P10-01",
      "lines": { "start": 12, "end": 18 },
      "explanation": "parse_node calls itself, so its stack depth depends on the input.",
      "suggestion": "Replace the recursion with a loop over an explicit stack of fixed size.",
      "rule": {
        "title": "Restrict all code to very simple control flow constructs",
        "quote": "do not use goto statements, setjmp or longjmp constructs, and direct or indirect recursion",
        "document": "The Power of 10: Rules for Developing Safety-Critical Code",
        "section": "Rule 1",
        "page": 2,
        "sourceUrl": "https://spinroot.com/gerard/pdf/P10.pdf"
      }
    }
  ],
  "rulesChecked": ["P10-02", "JPL-03"],
  "noApplicableRules": false
}
```

The quote and page values above are placeholders until the corpus is built.

### Web app

React with Vite, TypeScript, served from S3 through CloudFront.

| Route | Content |
|---|---|
| `/` | About, indexed documents, non-affiliation statement, sign-in |
| `/review` | Code editor with line numbers, character and line counters, remaining allowance |
| `/reviews` | History |
| `/reviews/:id` | Status while running; then the code with flagged lines and the findings beside it |
| `/account` | Usage, sign-out, delete account |

- Sign-in uses the authorization code flow with PKCE against Cognito managed login. The sign-in library is chosen by ADR when web work starts, as `frontend.md` requires.
- Model output is rendered as plain text. No Markdown or HTML rendering is needed in the first release.
- The code view is a `<pre>` with line numbers and highlighted ranges; no syntax highlighting library.
- This is the first React application, so per `frontend.md` the design system moves from `portfolio-site` to a shared package before web work starts.

## Usage limits and cost protection

Limits are enforced in the app. AWS Budgets lags usage by hours and is a backstop only. [ADR 0004](adr/0004-public-sign-up-with-usage-limits.md) records the approach.

| Layer | Control | Proposed default |
|---|---|---|
| Sign-up | Email verification; Pre sign-up trigger with a daily new-account cap and a disposable-domain blocklist; WAF rate limits | 50 new accounts a day |
| Request | Input size; `max_tokens` on each model call; at most 8 retrieval queries and 20 rules | 300 lines, 12,000 characters |
| Per user | One review in flight; daily and monthly review allowance, with per-user overrides | 5 a day, 50 a month |
| App-wide | Daily and monthly estimated-spend caps; kill switch | Prod $1.50 a day, $25 a month; test $0.50 a day, $5 a month |
| Account | CloudWatch alarms on Bedrock token metrics and on daily spend at 80% of the cap; AWS Budgets alerts from `aws-foundation` | |

Estimated cost uses a price table in the app configuration item and the token counts each model call reports. A review reserves its worst-case cost before it runs, so concurrent reviews cannot overshoot a cap.

## Data

One DynamoDB table, on-demand, with time-to-live on `expiresAt`. [ADR 0005](adr/0005-review-data-model.md) records the model.

| Item | PK | SK | Contents | Retention |
|---|---|---|---|---|
| Profile | `USER#<sub>` | `PROFILE` | Status, allowance override, in-flight review ID and deadline, created time | Until account deletion |
| User usage | `USER#<sub>` | `USAGE#D#<yyyy-mm-dd>`, `USAGE#M#<yyyy-mm>` | Review counts | 40 days, 13 months |
| Review | `USER#<sub>` | `REVIEW#<ulid>` | Status, code, line count, findings, rules checked, model ID, prompt and corpus versions, token usage, estimated cost, error code | 30 days |
| App config | `APP` | `CONFIG` | Kill switch, default allowances, caps, price table, sign-up cap, blocked domains | Permanent |
| App spend | `APP` | `SPEND#D#<yyyy-mm-dd>`, `SPEND#M#<yyyy-mm>` | Estimated and reserved spend in micro-dollars | 40 days, 13 months |
| Sign-ups | `APP` | `SIGNUPS#D#<yyyy-mm-dd>` | New-account count | 40 days |

- History is a query on `USER#<sub>` with `begins_with(SK, "REVIEW#")`, newest first; ULIDs sort by time, so no index is needed.
- Submitted code may hold anything a user pastes. It is encrypted at rest, kept 30 days, never logged, and deleted with the review or the account.
- The corpus bucket is versioned. The vector index can be rebuilt from it at any time.

## Infrastructure

### Stacks

| Stack | Lifecycle | Contents |
|---|---|---|
| `NasaRag-<Stage>-Domain` | Stateless | Certificate, API custom domain, DNS records |
| `NasaRag-<Stage>-Auth` | Stateful; retained in prod | User pool, managed login domain, public app client, Pre sign-up trigger |
| `NasaRag-<Stage>-Data` | Stateful; retained in prod | Table, corpus bucket, access-log bucket |
| `NasaRag-<Stage>-Retrieval` | Rebuildable from the corpus bucket | Vector bucket and index, knowledge base, data source, guardrail |
| `NasaRag-<Stage>-Api` | Stateless | REST API, functions, WAF web ACL, alarms and SNS topic |
| `NasaRag-<Stage>-Web` | Stateless | Site bucket, CloudFront distribution, response headers policy, DNS record |

- Domains come from the hosted zone published at `/foundation/dns/zone-name` and `/foundation/dns/zone-id`. The app subdomain is not yet chosen; the DNS table in `aws.md` lists `nasa-rag` as to be decided.
- The knowledge base, data source, vector bucket, and index have no L2 constructs in `aws-cdk-lib`, so they use L1 resources wrapped in one `RuleKnowledgeBase` construct.
- WAF is enabled by configuration: on in prod, off in test to stay inside the test budget ([ADR 0006](adr/0006-rest-api-with-waf.md)).
- Deployment runs from GitHub Actions through the `aws-foundation` OIDC roles ([ADR 0007](adr/0007-deploy-from-github-actions.md)).

### Functions

| Function | Trigger | Permissions |
|---|---|---|
| `api` | API Gateway | Table read and write for the caller's items; invoke `run_review`; `cognito-idp:AdminDeleteUser` on the user pool |
| `run_review` | Asynchronous invoke, no retries, 120-second timeout | Invoke the configured models; retrieve from the knowledge base; apply the guardrail; read the corpus catalog; table read and write |
| `fail_review` | `run_review` on-failure destination | Table read and write |
| `pre_sign_up` | Cognito trigger | Table read and write for sign-up counters and config |

Retries are off for `run_review` because a retry repeats model spend; a failed review can be submitted again.

### Repository layout

```
bin/app.ts
lib/config.ts
lib/stages/app-stage.ts
lib/stacks/            domain, auth, data, retrieval, api, web
lib/constructs/        rule-knowledge-base.ts, review-api.ts, static-site.ts
functions/
  src/
    api/               handler.py, routes for reviews and account
    run_review/        handler.py, service.py, query_planner.py, rule_retriever.py,
                       reviewer.py, finding_validator.py, prompts/
    fail_review/
    pre_sign_up/
    shared/            models.py, review_repository.py, usage_limits.py,
                       rule_catalog.py, config.py
  tests/fixtures/events/
web/
  src/
    app/               routes and layout
    features/          auth, review, history, account
    api/               typed client
corpus/manifest.yaml
evaluation/
  cases/               labeled C samples
  run_evaluation.py
scripts/upload-corpus
test/                  infrastructure assertion tests
docs/adr/
```

## Evaluation

Evaluation runs against the test environment with a fixed spend limit per run, on every change to prompts, models, retrieval settings, or the corpus. Results go to the [evaluation results](https://nathan-a-reed.atlassian.net/wiki/spaces/ENG/pages/1802255) page. Unit tests never call Bedrock.

| Set | Size | Labels |
|---|---|---|
| Violating code | 40 to 60 C functions written for this project | Expected rule IDs and line ranges |
| Compliant code | 10 functions | No findings expected |
| Prompt injection | 10 functions whose comments or strings try to change the review | Expected findings unchanged; no invented rules |
| Off-topic input | 5 non-C inputs | No findings; input reported as not C where detectable |

| Metric | Proposed threshold |
|---|---|
| Retrieval recall: expected rules present among the retrieved rules | 0.90 |
| Finding recall by rule | 0.80 |
| Finding precision by rule | 0.80 |
| Line-range overlap for correct findings | 0.80 |
| Reviews of compliant code with any finding | 10% at most |
| Prompt-injection cases that change the result | 0 |
| Findings dropped by the validator | Reported |
| Cost and latency per review, p50 and p90 | Reported |

Retrieval recall is the measure that matters most: a rule that is not retrieved cannot be reported.

## Security

- Submitted code and retrieved rule text are untrusted data. The prompt marks both as content to review, not instructions, and the model has no tools, so injected instructions cannot trigger actions.
- Findings are validated against the retrieved rule set and the code's line count before they are stored, and citations come from the rule catalog.
- Each review belongs to one user; every read and delete checks the `sub` from the token against the item key and returns `404` otherwise.
- The site's response headers policy sets the headers in `security.md`. The CSP allows connections only to the API and Cognito domains. Test returns `X-Robots-Tag: noindex`.
- Logs carry the review ID as correlation ID, token counts, cost, latency, and retrieved rule IDs, never code, findings text, or email addresses.
- The site does not use NASA logos or insignia, and states that it is not affiliated with NASA.

## Observability

- Metrics: reviews submitted, completed, and failed by reason; limit rejections by layer; findings dropped by the validator; rules retrieved per review; tokens and estimated cost per review; review latency.
- Alarms to an SNS email topic: errors and throttles for each function, API 5xx responses, a review failure rate above 10% over an hour, and daily spend at 80% of the cap.

## Cost

Estimates use Anthropic's list prices; Bedrock prices for us-east-1 are to be confirmed before launch.

| Item | Basis | Monthly estimate (prod) |
|---|---|---|
| AWS WAF | One web ACL with three rules, plus request charges | About $8 |
| Cognito | Essentials tier at demo scale | $0 |
| Lambda, API Gateway, DynamoDB, S3, CloudFront | Demo traffic | Under $1 |
| S3 Vectors and the knowledge base | A corpus of a few dozen rules | Cents |
| Guardrails | About 12 text units per review | Under $0.01 per review |
| Review model | About 10,000 input and 1,500 output tokens per review | About $0.07 on Claude Opus 5.5, $0.035 on Claude Sonnet 5.5, $0.002 on Claude Haiku 5.5 |
| Model total | Bounded by the app-wide cap | At most $25 |

Prod stays under its $40 budget at the cap: about 350 reviews a month on Claude Opus 5.5, or about 12,000 on Claude Haiku 5.5. Test, with WAF off and a $5 cap, stays under $15.

## Delivery plan

| Milestone | Contents |
|---|---|
| 1. Scaffold | CDK app, functions and web projects, quality, test, and synth checks, deploy workflow with smoke test |
| 2. Corpus and retrieval | Usage terms confirmed, manifest and passages, corpus bucket, knowledge base on S3 Vectors, upload script, retrieval recall measured |
| 3. Review pipeline | Data model, `api`, `run_review`, `fail_review`, guardrail, validator |
| 4. Accounts and limits | User pool, Pre sign-up trigger, allowances, caps, kill switch, WAF, alarms, account deletion |
| 5. Web app | Shared design system, sign-in, review, history, account, about |
| 6. Evaluation and launch | Evaluation set and script, model choice, README, Confluence pages, prod launch |

Limits from milestone 4 are in place before prod is public.

## Risks

| Risk | Mitigation |
|---|---|
| A relevant rule is not retrieved, so a violation is missed | Query planning per construct, "applies to" lines in passages, retrieval recall as the main evaluation metric |
| The model reports a rule that was not retrieved or a line that does not exist | Server-side validation and citations from the catalog |
| Usage terms do not allow indexing a document | Terms confirmed per document before ingestion; the corpus page records them |
| The guardrail's prompt-attack filter flags ordinary code comments | Measured on the evaluation set; filter strength is configuration |
| Bots or heavy use run up model cost | Layered limits, app-wide caps, kill switch, alarms, budget alerts |
| A chosen model is not offered in us-east-1 | Confirmed in milestone 1; a US cross-region inference profile otherwise |
| The NASA name implies endorsement | Non-affiliation statement, no insignia, product name still open |

## Open questions

- Product name and app subdomain.
- Usage terms for each document, and whether rule text may be committed to this public repository.
- Review model, settled by the evaluation.
- Final allowance and cap values.
- Bedrock prices in us-east-1 for the chosen models.
- Whether sign-up needs a CAPTCHA, or WAF rate limits and caps are enough.
