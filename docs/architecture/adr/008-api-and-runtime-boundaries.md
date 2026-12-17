# ADR-008 — Contract-first APIs and small deployment footprint

- Date: 2026-12-17
- Issue: #13
- Status: recommended MVP baseline; subject to downstream validation (owner-directed workflow in ADR-006)

## Context
Frontend, workers, AI and future repos should evolve independently without extra services prematurely.

## Alternatives considered
Ad hoc endpoints and shared source imports; GraphQL-first custom surface; versioned JSON/OpenAPI with typed events.

## Decision
Use FastAPI/Python API and versioned JSON/OpenAPI, generated TypeScript client, explicit event/task contracts, opaque IDs, error and pagination conventions, idempotency keys. Separate web/API and worker processes in local Docker Compose; private object storage, queue and DB; isolated staging/production when approved. Mock source and model integrations initially.

## Rationale
Contract tests and versioning enable parallel development and later extraction; fewer initial services reduce cost.

## Consequences and risks
Schema drift, client compatibility, poor observability or vendor-specific config. Pin versions in downstream task; CI verifies contracts, migration tests and builds; track queue lag and correlation IDs. Protect secrets and signed URLs.

## Revisit conditions
Revisit API strategy or deployment footprint based on concrete clients, performance, cost and security requirements. Runtime versions, hosting, secret manager and object-store vendor are unresolved.
