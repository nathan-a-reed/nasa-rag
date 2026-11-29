# 0007. Deploy from GitHub Actions

Status: Proposed
Date: 2026-11-29

## Context

`CLAUDE.md` lists CodePipeline through CDK Pipelines as the planned CI/CD, to be confirmed at scaffolding. Since then `aws-foundation` has provided a GitHub OIDC deployment role per repository and account, trusted only for this repository's `test` and `prod` GitHub environments, and this repository has those environments, with approval required for `prod`. `security.md` requires prod deploys to run only from `main` through a protected GitHub environment. `personal-mcp` deploys from GitHub Actions on the same foundation.

## Decision

- A GitHub Actions workflow deploys on every merge to `main`: synth with cdk-nag, deploy to test, run the smoke tests.
- Prod deploys run from `main` through the `prod` environment, which requires approval.
- Workflows authenticate with the foundation's OIDC roles; account IDs and role ARNs are GitHub environment variables.
- Pull request checks (quality, tests, synth) run in GitHub Actions as well.
- `CLAUDE.md` is updated to match once this ADR is accepted.

## Alternatives

| Alternative | Why not |
|---|---|
| CDK Pipelines on CodePipeline | The pipeline lives in one account and deploys to the other through CDK bootstrap trust, while the foundation's deployment model is built on per-environment OIDC roles. It also duplicates the approval gate GitHub environments already give. |
| Manual deploys from a workstation | Not reproducible and not allowed for test and prod. |

## Consequences

- One CI system for checks and deploys, matching `personal-mcp`.
- Deploy history lives in GitHub Actions rather than CodePipeline.
- Removes the need for the CodeConnections connection in this repository.
