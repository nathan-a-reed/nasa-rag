# 0006. Serve the API from an API Gateway REST API behind AWS WAF

Status: Proposed
Date: 2026-11-29

## Context

`POST /reviews` incurs model cost per request, so it must be rate limited (`security.md`). Public sign-up exposes the Cognito user pool to automated sign-ups. AWS WAF bills a monthly fee per web ACL and per rule whether or not traffic arrives, so it needs an ADR (`aws.md`).

A regional WAF web ACL can be associated with API Gateway REST APIs and Cognito user pools, but not with API Gateway HTTP APIs.

## Decision

- The API is a regional API Gateway REST API with a Cognito user pool authorizer, served at `api.<app domain>` with the default `execute-api` endpoint disabled.
- One regional web ACL is associated with both the API stage and the user pool. It has a rate-based rule per IP address and the AWS managed IP reputation rule group.
- Stage throttling limits overall request rate as a second layer.
- WAF is controlled by configuration: on in prod, off in test.

## Alternatives

| Alternative | Why not |
|---|---|
| HTTP API | Cheaper per request and simpler, but cannot take a WAF web ACL; rate limiting would rest on application quotas and stage throttling alone. |
| AppSync | Adds GraphQL for a handful of REST-shaped operations. |
| API behind CloudFront with a global web ACL | Needs a second web ACL for the user pool anyway, and adds origin protection work. |
| No WAF; application quotas only | Allowed by `security.md`, but leaves sign-up and sign-in open to automated abuse, which quotas do not cover. |

## Consequences

- About $8 a month in prod for the web ACL, its rules, and requests.
- Test runs without WAF, so WAF rules are first exercised in prod; they are covered by infrastructure assertion tests and checked after the first prod deploy.
- Cognito threat protection (Plus tier) remains an option if bots get past these controls.
