# ADR-003 — Transactional outbox and controlled at-least-once delivery

- Date: 2026-12-17
- Issue: #13
- Status: recommended MVP baseline; subject to downstream validation (owner-directed workflow in ADR-006)

## Context
Async AI tasks and authorized submission attempts must survive failures without uncontrolled duplicate side effects.

## Alternatives considered
Synchronous form submission; DB polling alone; broker without outbox; transactional outbox and worker.

## Decision
Persist application intent, approval and outbox in one DB transaction. Use Celery with a Redis/Valkey-compatible broker after compatibility checks; relay publishes durable event IDs, worker leases and deduplicates by intent and attempt. A stable tenant/candidate/job application intent is distinct from approval version and retry attempt; retries never create a new intent. Recheck actor, scope and exact approved payload before dispatch.

## Rationale
Decouples request latency while the database preserves recovery history. At-least-once delivery is expected; no claim of exactly-once external submission.

## Consequences and risks
Crash after external acceptance can leave unknown state. Persist attempt before action, reconcile uncertain outcomes rather than blindly resubmit. Revocation blocks new authorizations; an external request already in flight may not be cancellable. Bounded retries and quarantine; synthetic failure tests gate live usage.

## Revisit conditions
Revisit broker/worker choice when measured durability, recovery cost or throughput fails; actual adapter capabilities determine whether automatic reconciliation is safe.
