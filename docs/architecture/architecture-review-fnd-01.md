# FND-01 architecture review

Design-level review dated 2026-12-17. Scope: issue #13. No application code, vendor account or runtime test exists yet.

## Acceptance mapping

| Requirement | Evidence | Design review |
|---|---|---|
| ADR options, rationale, risks, revisit conditions | ADR 001–008 | documented |
| component ownership | component-ownership.md | documented, logical owners only |
| unresolved vendor decisions | decision register below | documented |
| governance | git-workflow.md, change record 0001 | owner-directed branch policy documented |

## Scenario walkthrough

| Scenario | Expected design | Implementation evidence needed |
|---|---|---|
| Duplicate job ingest | source/fingerprint uniqueness, upsert and provenance | ingestion replay/constraint test |
| Concurrent application intent | stable tenant/candidate/job intent uniqueness; approval versions separate | duplicate race/integration test |
| Crash after remote accepts | record unknown; reconcile before any retry | injected crash test |
| Revocation before dispatch | check current scoped consent and exact approval before authorizing dispatch; queued work denied | deterministic race test |
| Revocation after request in flight | do not promise cancellation of external action; record status and reconcile; stop subsequent actions | in-flight failure/manual process test |
| Cross-tenant profile/objects/queue | scoped service, RLS, object grants and worker context; minimal shared identity status | API, DB, object and worker isolation matrix |
| Malicious job ad/model result | untrusted data, schema/evidence checks and independent authorization | injection/factuality tests |
| Broker loss | database outbox remains durable and relay recovers; no blind submission replay | failure/restart test |
| Cost spike | metering, task budgets and tenant quotas | usage/limit test |

Design consistency reviewed against the PRD, logical model, API contracts, security baseline and operations runbook. All checks here are documented reasoning, not executed runtime tests or independent approval.

## Pending decisions / validation

- Runtime and package versions, exact PostgreSQL/pgvector versions, broker (Redis or Valkey) compatibility and pinning: FND-02 / OPS-01.
- Identity provider, MFA configuration, role and consent policies: SEC-01/02 and PROD-02; no provider selected.
- Cloud/hosting region, managed database, private object storage, secret manager and telemetry provider: OPS-01/03/04; no procurement or production setup.
- Model providers, model selection, prompt evaluation thresholds and budget: AI-01/05; mock first.
- Job-source authorization, credential lifecycle, connector capabilities and commercial terms: JOB-01 and GROW-03; no live integration.
- Licensing, privacy/retention policy and professional review: SEC-05/07 and product owner; no actual personal data.
- Pilot targets, selection and release approval: PROD-03 and QA-07; no schedule or cost guarantee.

Proposed design choices can guide foundation work; downstream issues must validate specifics. Record unresolved tradeoffs rather than treating them as owner-approved vendor choices.
