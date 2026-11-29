# 0001. Run reviews as a fixed pipeline on Lambda

Status: Proposed
Date: 2026-11-29

## Context

A review takes one C function and returns findings against the indexed rules. The steps are known in advance: screen the input, plan retrieval queries, retrieve rules, call the review model, validate the findings. A review can take 10 to 60 seconds, mostly model time.

Functions are Python on Lambda (`python.md`). Lambda response streaming is available on Node.js managed runtimes and custom runtimes, not on the Python managed runtime. API Gateway integrations time out after 29 seconds by default.

The earlier question-answering outline proposed an agent on Amazon Bedrock AgentCore Runtime, written in TypeScript.

## Decision

- The review is a fixed pipeline in a Python function, `run_review`. The application decides each step; the model has no tools.
- The API accepts a review with `POST /reviews`, returns `202` and the review ID, and invokes `run_review` asynchronously. The browser polls `GET /reviews/{id}`.
- `run_review` has retries off and a 120-second timeout. Its on-failure destination, `fail_review`, marks the review failed and releases the usage reservation.
- Results are returned whole when the review completes, not streamed.

## Alternatives

| Alternative | Why not |
|---|---|
| Agent on AgentCore Runtime | The steps are fixed, so a model-driven loop adds cost, latency, and variance without improving the result. A second runtime and language would also depart from the Python standard. Remains an option for question answering. |
| Synchronous API call | Reviews can exceed the API Gateway timeout. |
| Streaming from a Lambda function URL | Needs a custom runtime or adapter for Python. Findings are only useful once validated, so streaming partial output gains little. |
| Step Functions | Adds a service for a pipeline with no branching or waiting. Worth revisiting if reviews gain long-running steps. |
| SQS between the API and the worker | Asynchronous invoke with an on-failure destination gives the same decoupling with fewer resources at this volume. |

## Consequences

- Each review costs at most two model calls, a guardrail check, and up to eight retrievals, which keeps cost per review predictable for the usage limits.
- Users wait with a progress state rather than watching findings appear.
- A Lambda timeout or crash leaves no partial result; `fail_review` records the failure and the user can resubmit.
- Question answering, when added, may justify streaming or an agent; that will be a separate decision.
