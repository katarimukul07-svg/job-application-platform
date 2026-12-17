# Decisions, assumptions and risk register

## Confirmed product direction
- B2B staffing/candidate-marketing companies; US IT first, other industries later.
- Invite-only candidates; single account with representation conflict detection and neutral resolution.
- Low-cost architecture; test synthetic and then real consenting profiles.
- One public monorepo now, with frontend/backend/AI extraction later.

## Architecture decisions
See [ADR index](../architecture/adr/README.md) for the reviewed design baseline, [component ownership](../architecture/component-ownership.md) and [unresolved vendor choices](../architecture/architecture-review-fnd-01.md). These are recommendations pending downstream validation, not vendor contracts.
ADR-001: modular monolith; lower operating complexity, separate worker process. Revisit at independent scaling/ownership need.
ADR-002: PostgreSQL + pgvector; transactional integrity and vector search in one system. Benchmark before specialized vector store.
ADR-003: durable queue with outbox; at-least-once delivery and explicit dedup/reconciliation.
ADR-004: model abstraction; per-task evaluation and cost tracking; avoid vendor lock-in.
ADR-005: authorized integration first, manual fallback; no scraping bypass.
ADR-006: public monorepo, branch-first changes and documented merge history; no PII/secrets; licensing decision pending.
ADR-007: tenant isolation and restricted shared identity.
ADR-008: versioned API and small deployment footprint.

## Risks
| Risk | Mitigation | State |
|---|---|---|
| Job-source access restricted | source registry and permission checks; manual fallback | open |
| AI fabricates candidate claims | evidence validation and human approval | open |
| Tenant/candidate leakage | restricted identity service, RLS, tests | open |
| Double external submission | idempotency and reconcile ambiguous outcomes | open |
| Conflicting representation | neutral review, candidate choice, restricted display | open |
| Costs exceed margin | quotas, metering and model evaluation | open |
| Employment/privacy requirements | jurisdiction and counsel review before real pilot | open |
| Low user adoption | measured design partner pilot and feedback | open |

Open decisions: name/brand, legal review, terms/consent wording, conflict SLA, final pricing, licensing, vendors, source agreements, model selection, timeline and pilot cohort. Update ADRs and release gates as decisions become confirmed.
