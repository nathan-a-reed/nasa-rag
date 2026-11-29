# 0003. Call Claude through the Anthropic SDK's Bedrock client

Status: Proposed
Date: 2026-11-29

## Context

`run_review` calls Claude on Amazon Bedrock twice per review: query planning and the review itself. Both need output that matches a schema. Current Claude models such as Claude Opus 5.5 and Claude Sonnet 5.5 reject forced tool choice, so schema-shaped output comes from structured outputs (`output_config.format`) or from strict tools with automatic tool choice. The calls also set effort, cache the system prompt, and must handle the `refusal` stop reason.

`boto3` is the approved AWS SDK (`python.md`). The `anthropic` Python package is not on the approved list, so adding it needs an ADR (`engineering.md`).

## Decision

- Use the `anthropic` package's Bedrock Mantle client (`AnthropicBedrockMantle`) for model calls, with structured outputs parsed into Pydantic models.
- Use `boto3` for every other AWS call, including knowledge base retrieval and guardrails.
- Pin the version in `uv.lock` and bundle it for `arm64`. Model IDs, effort, and `max_tokens` come from configuration.
- Wrap the client in one adapter, `reviewer.py`, so services depend on an interface and tests use a fake.

## Alternatives

| Alternative | Why not |
|---|---|
| `boto3` Converse API | Approved and already bundled. Its request shape is provider-neutral, Claude-specific fields go through `additionalModelRequestFields`, and support for structured outputs and effort on current models through Converse is not confirmed. Worth re-checking before this ADR is accepted, since it would avoid the dependency. |
| `boto3` InvokeModel with raw Messages API bodies | Works without a new dependency, but hand-builds request and response types that the SDK already provides and validates. |
| Writing our own HTTP client with SigV4 | More code to secure and maintain than the dependency. |

## Dependency assessment

| Criterion | Assessment |
|---|---|
| Problem solved | Typed Messages API access on Bedrock, including structured outputs, effort, caching, and refusal handling |
| License | MIT |
| Maintenance | Maintained by Anthropic, with frequent releases |
| Size | Depends on an HTTP client, `pydantic`, and a few small packages, one of which may ship compiled wheels that must be built for `arm64`. `pydantic` is already approved. The exact list is checked when it is added. |
| Security history | To be checked against the GitHub advisory database when it is added |

## Consequences

- One more runtime dependency to update through Dependabot, with its transitive packages.
- Two SDKs in the worker: `anthropic` for models, `boto3` for AWS services.
- New Messages API features are available on Bedrock without waiting for Converse support.
