# Engineering roadmap — gates, not promised dates

| Phase | Deliverables | Exit gate |
|---|---|---|
| 0 Foundation | monorepo, ADRs, dev tooling, schema, contracts, CI and synthetic fixtures | reproducible local setup and review |
| 1 Tenancy | auth, invitations, roles, tenant isolation, consent and conflict model | cross-tenant and revocation tests pass |
| 2 Core workflow | job registry, permitted ingestion, dedup, matching, profile/document drafts | synthetic matching and consent tests |
| 3 Application tracking | review, approved payload, outbox/queue, manual submission tracking, reconciliation | no duplicate side effects in fault tests |
| 4 Pilot | dashboards, usage quotas, security review, onboarding and limited consenting cohorts | pilot approval and incident-free acceptance gates |
| 5 Expand | assessments, interview practice, billing, licensed integrations, scale | measurable customer value and approved release |

## Initial backlog
- FND-01 choose package managers, runtime versions, environments and dependency pinning.
- FND-02 implement containerized PostgreSQL and broker with migration tooling.
- FND-03 generate OpenAPI contracts and CI checks; document local startup.
- SEC-01 implement tenant invitation/RBAC; SEC-02 RLS and cross-tenant test matrix.
- CAN-01 verified invitation, shared identity and tenant representation; CAN-02 consent and revocation; CAN-03 neutral conflict review.
- JOB-01 source permission registry and fixture adapter; JOB-02 normalized dedup.
- AI-01 provider mock and schema; AI-02 evidence-based matching; AI-03 document factuality.
- APP-01 draft approval hash; APP-02 transactional outbox/idempotent workers; APP-03 tracking, unknown outcomes and reconciliation.
- QA-01 synthetic and failure test harness; OPS-01 telemetry, usage and backups; PILOT-01 consenting partner release.
 
## Definition of done
Acceptance criteria met, relevant tests passing, review of security and data handling, migration/recovery plan, docs updated, no secrets or data in Git, observability in place. Require explicit production release approval.

## Git approach
Every change originates on an issue-specific branch; verified direct fast-forward merges without a required PR are permitted during the design stage. Each merge includes a [change record](../changes/TEMPLATE.md) and [changelog entry](../../CHANGELOG.md); retain source branches and never force-push main. See [mandatory Git workflow](../governance/git-workflow.md). Review and applicable tests or CI are required; formal branch protection will be considered with the owner in later foundation work. Conventional commits recommended. Split repo only after stable contracts, clear ownership, versioning and independent deployment requirements. No implementation has been started beyond this documentation baseline.
