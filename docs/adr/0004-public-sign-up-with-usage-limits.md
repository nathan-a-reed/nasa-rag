# 0004. Open sign-up, bounded by usage limits enforced in the app

Status: Proposed
Date: 2026-11-29

## Context

The app is a public portfolio demo, so visitors should be able to try it. Every review spends Bedrock tokens, and the prod account's budget is $40 a month for everything it runs. AWS Budgets data lags usage by hours, so it cannot stop a burst of abuse in time.

Users authenticate with Cognito and the app owns its user pool (`security.md`).

## Decision

- Anyone can sign up through Cognito managed login with an email address. An account can submit reviews only after its email is verified.
- A Pre sign-up trigger rejects sign-ups beyond a daily cap and from a configurable list of disposable email domains.
- AWS WAF rate-limits sign-up, sign-in, and API requests per IP address in prod ([ADR 0006](0006-rest-api-with-waf.md)).
- Each user has a daily and a monthly review allowance, with optional per-user overrides, and at most one review in flight.
- App-wide daily and monthly caps on estimated spend stop new reviews when reached. A kill switch stops them at once.
- Before a review runs, a single DynamoDB transaction checks the kill switch, the caps, the allowance, and the in-flight rule, then reserves the review's worst-case cost. When the review ends, the reservation is replaced with the actual cost, including on failure.
- Limits, caps, the price table, and the kill switch live in the app configuration item and are changed by a script.
- Allowances are counted in reviews, which users can understand; caps are counted in estimated dollars, which bound the bill.

## Alternatives

| Alternative | Why not |
|---|---|
| Invite-only allowlist | Lowest abuse risk, but visitors cannot try the demo. |
| Anonymous use with per-IP limits | Easiest for visitors, but IP limits are easy to evade and give no per-user history. |
| Token allowances shown to users | Accurate, but token counts mean little to users; review counts are bounded because input and output sizes are bounded. |
| AWS Budgets actions alone | Lag by hours. Kept as a backstop in `aws-foundation`. |

## Consequences

- Worst-case monthly model spend equals the monthly cap.
- When a cap is reached the demo pauses for everyone until the reset; sign-in and history still work.
- Reservations make reviews slightly harder to start under contention, which is intended.
- The app stores email addresses only in Cognito; DynamoDB items are keyed by the `sub` claim.
