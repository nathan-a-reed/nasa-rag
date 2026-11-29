# 0005. Store users, reviews, and usage in one DynamoDB table

Status: Proposed
Date: 2026-11-29

## Context

The app stores profiles, reviews with their submitted code and findings, usage counters for allowances and caps, and app configuration. Access patterns are few: one user's reviews newest first, one review by ID, one user's counters for today and this month, the app's counters and configuration. Usage checks must be atomic with the reservation that starts a review.

Submitted code may contain anything a user pastes, including secrets or proprietary code.

## Decision

- One on-demand table with partition key `PK` and sort key `SK`, point-in-time recovery in prod, encrypted with an AWS-managed key, and time-to-live on `expiresAt`.
- A user's items live under `USER#<sub>`: `PROFILE`, `USAGE#D#<yyyy-mm-dd>`, `USAGE#M#<yyyy-mm>`, and `REVIEW#<ulid>`.
- App items live under `APP`: `CONFIG`, `SPEND#D#<yyyy-mm-dd>`, `SPEND#M#<yyyy-mm>`, and `SIGNUPS#D#<yyyy-mm-dd>`.
- Review IDs are ULIDs, so a query on `begins_with(SK, "REVIEW#")` in reverse order lists history newest first without an index.
- Reviews, including their code, expire after 30 days. Daily counters expire after 40 days and monthly counters after 13 months.
- Deleting an account deletes every item under `USER#<sub>` and then the Cognito user.
- Each review records the model ID, prompt version, and corpus version that produced it.

## Alternatives

| Alternative | Why not |
|---|---|
| Separate tables per entity | More resources and no transaction benefit at this scale. |
| Code in S3, metadata in DynamoDB | Code is at most 12,000 characters, well inside the item limit; a second store adds a consistency problem. |
| Keeping reviews until the user deletes them | Retains possibly sensitive code longer than the feature needs. |

## Consequences

- The reservation transaction spans the user's profile and counters and the app's counters in one table.
- The `APP` partition takes a write per review; that is far below partition limits at demo traffic.
- Users lose reviews after 30 days, which the app states.
- A customer-managed KMS key can be added later if access to submitted code must be audited separately.
