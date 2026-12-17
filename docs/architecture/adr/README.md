# Architecture decision records

Issue #13. These are recommended engineering baselines for the MVP, not installed components or approved vendor contracts. They may be superseded by a new ADR and change record; do not silently rewrite a historical decision. Each includes trade-offs, risks and revisit conditions.

| ADR | Decision |
|---|---|
| [001](001-modular-monolith.md) | Modular monolith and extractable boundaries |
| [002](002-postgresql-and-vectors.md) | Transactional relational database and derived vectors |
| [003](003-durable-application-workflow.md) | Transactional outbox and at-least-once execution |
| [004](004-model-gateway.md) | Provider-neutral AI and evaluation |
| [005](005-authorized-integrations.md) | Permission-gated adapters and manual fallback |
| [006](006-public-monorepo.md) | Public monorepo, branch and change management |
| [007](007-tenant-isolation.md) | Tenant isolation and minimal shared identity |
| [008](008-api-and-runtime-boundaries.md) | Contract-first API and runtime boundaries |

See [component ownership](../component-ownership.md) and [architecture review](../architecture-review-fnd-01.md).
