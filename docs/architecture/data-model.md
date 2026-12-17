# Logical data model

Use UUID identifiers, UTC timestamps, version columns, foreign keys and migration-controlled changes. Model is provisional.

| Entity | Key fields and purpose |
|---|---|
| tenant | id, name, state, policy_version |
| user | id, external_subject; authentication reference |
| membership | tenant_id, user_id, role, state |
| candidate_identity | id, verified identity references, protected dedup key; identity service only |
| candidate_profile | candidate_id, version, verified facts, source, update time; controlled access |
| representation | tenant_id, candidate_id, state, start/end, consent_id |
| consent | candidate_id, tenant_id, scope, purpose, allowed channels, granted_at, expires_at, revoked_at |
| conflict_case | identity reference, status, authorized reviewer, neutral decision, rationale visibility |
| job_source | id, connector, permission status, scope and retention |
| job | id, source job ID, normalized fingerprint, company, title, skill evidence, posting URL, freshness |
| match | tenant_id, candidate_id, job_id, evidence, score version, model version |
| document | tenant_id, candidate_id, type, object_key, version, hash, verified facts |
| application | tenant_id, candidate_id, job_id, state, approved_payload_hash, idempotency_key |
| approval | application_id, actor, consent_id, payload_hash, timestamp, decision |
| attempt | application_id, attempt_no, connector, status, external_ref, evidence, retry_after |
| outbox | id, tenant_id, event_type, payload_ref, status, unique event key |
| audit_event | tenant_id, actor, action, target, result, request_id, time |
| usage_event | tenant_id, task, model/provider, tokens/compute, estimated cost |

Tenant-scoped indexes and unique constraints include tenant_id. Candidate and job account dedup are separate concerns; cross-company conflicts do not grant access. Encrypt contact and document data. Store private content outside audit logs; hashes and opaque references support integrity without leaking resume text. Delete or restrict derived vectors when consent expires or is withdrawn according to approved retention policy.

Migration tests: forward migration, rollback/recovery, tenant isolation, FK integrity, idempotent insertion, duplicate races, revoke versus queued submission race.

See [MVP ERD and migration strategy](erd.md) for the detailed proposed relational design.
