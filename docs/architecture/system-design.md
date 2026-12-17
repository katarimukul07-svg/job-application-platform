# System architecture — v0.1

## Recommended baseline
Next.js + TypeScript (Tailwind and shadcn/ui), FastAPI/Python, PostgreSQL with pgvector, Celery backed by Redis or Valkey, provider-neutral AI gateway, S3-compatible object storage, Docker, GitHub Actions and Pytest/Playwright. Implementation choices are recommended baselines to validate, not installed dependencies. See [ADRs](adr/README.md), [component ownership](component-ownership.md), and [design review](architecture-review-fnd-01.md).

```mermaid
flowchart TD
 U[Recruiters and invited candidates] --> UI[Next.js web application]
 UI --> API[FastAPI modular monolith]
 API --> AUTH[Identity and tenant authorization]
 API --> DOM[Candidate, consent, jobs, applications]
 DOM --> DB[(PostgreSQL + pgvector)]
 DOM --> OBJ[(Private object storage)]
 DOM --> OUT[Transactional outbox]
 OUT --> Q[Celery queue]
 Q --> W[Worker processes]
 W --> AI[AI provider gateway]
 W --> INT[Authorized integration adapters]
 W --> DB
 API --> AUD[Audit and observability]
 W --> AUD
```

## Domain boundaries
Identity/tenant membership; global candidate identity (minimal, access restricted); tenant-specific representation; scoped consent; source registry and job normalization; matching; document generation; approval; applications; assessments later; usage and audit. Domain modules depend on contracts rather than another module's private tables. PostgreSQL is the source of truth; queue delivery is at-least-once; vectors are derived indexes.

## Application workflow
API writes application draft and outbox record transactionally. Worker leases work, validates consent and approved version immediately before any external action, and invokes only permitted adapters. Separate stable tenant/candidate/job application intent from approval version and connector attempt keys. Reapproval/retry must not create a duplicate intent. Revocation blocks new dispatch authorization; already in-flight remote work may not be cancellable. Persist attempts, external references and outcome evidence. If a remote outcome is ambiguous, reconcile before retrying; never blindly resubmit. Manual handoff is allowed where official integration unavailable.

## Isolation and scaling
Authenticate via trusted identity provider; derive user tenant membership server-side. enforce tenant_id in queries and row-level security as defense in depth; isolate object storage and queues/jobs logically. Cross-tenant candidate identity is mediated through narrow service APIs. Begin one API deployable and separate worker process; scale workers independently when backlog warrants; only extract services/repositories for genuine ownership, reliability or scaling needs.

## Availability
Backups, tested restore, structured logs, trace IDs, bounded retries, dead-letter queue and manual recovery. Dev/test use synthetic data; production isolated. Proposed initial targets: 99.5% service availability, p95 read response under 500 ms excluding external dependencies; RPO 24h/RTO 4h as pilot targets to validate.

## Repository separation
Frontend and API share OpenAPI contracts; AI uses explicit task/result schemas; integration adapters implement stable interfaces. Infra and CI may migrate independently after deployment contracts exist.
