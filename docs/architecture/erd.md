# MVP relational design — DATA-01

Proposed PostgreSQL design; no physical schema deployed. UUID primary keys and UTC timestamptz throughout. Mutable aggregates carry version for optimistic concurrency.

```mermaid
erDiagram
 TENANT ||--o{ MEMBERSHIP : contains
 USER_ACCOUNT ||--o{ MEMBERSHIP : joins
 USER_ACCOUNT ||--o| CANDIDATE_IDENTITY : owns
 CANDIDATE_IDENTITY ||--o{ REPRESENTATION : authorizes
 TENANT ||--o{ REPRESENTATION : holds
 REPRESENTATION ||--o{ CONSENT : records
 REPRESENTATION ||--o{ CANDIDATE_PROFILE : versions
 CANDIDATE_IDENTITY ||--o{ CONFLICT_CASE : flags
 JOB_SOURCE ||--o{ JOB : publishes
 REPRESENTATION ||--o{ MATCH : receives
 JOB ||--o{ MATCH : targets
 REPRESENTATION ||--o{ DOCUMENT : owns
 REPRESENTATION ||--o{ APPLICATION : owns
 JOB ||--o{ APPLICATION : targets
 APPLICATION ||--o{ APPROVAL : records
 CONSENT ||--o{ APPROVAL : authorizes
 APPLICATION ||--o{ ATTEMPT : tracks
 APPLICATION ||--o{ OUTBOX : emits
 TENANT ||--o{ AUDIT_EVENT : records
 TENANT ||--o{ USAGE_EVENT : meters
```

## Keys, constraints and access
| Entity | Scope | Constraints and indexes | Classification |
|---|---|---|---|
| tenant | global admin | PK id; state index | internal |
| user_account | restricted global | unique issuer + subject | restricted |
| membership | tenant | unique tenant/user; FK tenant and user; index user/state | confidential |
| candidate_identity | restricted global | unique user; protected dedup key unique; no tenant direct reads | restricted PII |
| representation | tenant | unique tenant/candidate; composite unique tenant/id; index candidate/state restricted to identity service | restricted |
| consent | tenant | FK tenant/representation; unique representation/version; index tenant/representation/revoked_at | restricted |
| candidate_profile | tenant | FK tenant/representation; unique representation/version; encrypted facts | restricted PII |
| conflict_case | restricted global | FK candidate; index status/created_at; minimal tenant-facing status only | restricted |
| job_source | global restricted admin | unique connector/source key; permission and retention metadata | internal |
| job | shared only when source permits | unique source/external ID; fingerprint and freshness indexes; private listings tenant scoped or excluded from shared catalog | internal/confidential |
| match | tenant | FK tenant/representation; FK job; index tenant/representation/score; model and evidence version | confidential |
| document | tenant | FK tenant/representation; unique representation/type/version; opaque object key and hash | restricted PII |
| application | tenant | FK tenant/representation and job; unique tenant/representation/job; unique tenant/idempotency key; index tenant/state/updated_at | restricted |
| approval | tenant | FK tenant/application and tenant/consent; exact payload hash; index tenant/application/time | restricted |
| attempt | tenant | FK tenant/application; unique application/attempt_no; index tenant/status/retry_after | restricted |
| outbox | tenant | FK tenant/application for submission events; unique event key; index status/available_at; nullable application for other event types | confidential |
| audit_event | tenant | append-only; index tenant/time and correlation ID; no raw PII | confidential |
| usage_event | tenant | unique tenant/event key; index tenant/time; nonnegative units and cost | confidential |

Every tenant table has non-null tenant_id, composite unique (tenant_id,id), and composite foreign keys for tenant-owned references. Version uniqueness includes tenant_id. Consent and approval must refer to the same representation as the application: enforce via composite keys including representation_id and transaction checks. Job access is checked server-side; private jobs require tenant-scoped access grants and must not enter shared search. Candidate profiles are tenant-specific versions; global identity is not a shared resume store. No cross-tenant application history disclosure.

## Security and concurrency
Enable and force RLS on tenant tables; app role is not owner, superuser or BYPASSRLS. Set verified tenant context transaction-locally; absent context denies access. Workers use scoped context; restricted identity/reviewer and migration roles separate. Object access and vector queries use the same authorization boundaries. Encrypt sensitive content; no PII in logs, public fixtures or outbox payloads. Retention periods remain open.

Lock application and current consent during authorization; record approval, payload hash and outbox atomically. Recheck current consent and payload before dispatch; already in-flight external actions may not be cancellable. Persist attempt before external call; unknown outcomes reconcile before retry. Duplicate prevention is per tenant intent, not a claim of exactly-once external delivery.

## Migration and recovery
Use versioned Alembic migrations (proposed tooling) with reviewed SQL. Order: roles/schemas and extensions; global entities; tenant entities and constraints; workflow/audit; indexes and RLS. Enable access only after policies and negative tests pass. Use expand/backfill/validate/contract for breaking changes; bounded batches, resumable backfills and lock monitoring. Test fresh install and upgrade from prior revision using synthetic data. Prefer forward fixes; reversible schema-only changes may downgrade after validation. Destructive changes require verified backup/PITR restore rehearsal, explicit approval and recovery plan; Git revert is not data rollback. Recovery objectives and hosting remain undecided.

## Validation plan
Test FK tenant mismatch, absent context, cross-tenant reads/writes, duplicate intent races, stale approval, revoke versus queued dispatch, unknown external outcome, migration upgrade/downgrade and backup restore. No database or runtime tests executed in this design task.
