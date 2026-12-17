# ADR-001 — Modular monolith with extractable boundaries

- Date: 2026-12-17
- Issue: #13
- Status: recommended MVP baseline; subject to downstream validation (owner-directed workflow in ADR-006)

## Context
MVP requires several domains and background work with one owner and low operating cost.

## Alternatives considered
Distributed microservices; one undifferentiated application; modular monolith with distinct worker deployment.

## Decision
Use Next.js/TypeScript UI and a FastAPI/Python modular monolith with an independently runnable worker. Keep domain interfaces and contracts stable; use one main database initially.

## Rationale
Simplifies deployment, transactional state and debugging without preventing later extraction. Modules own their persistence; cross-module calls use documented contracts.

## Consequences and risks
One deployable can concentrate faults and require coordinated releases. Avoid circular dependencies and monitor worker backlog; test module boundaries.

## Revisit conditions
Revisit when measured scaling, fault isolation, regulatory boundary or team/release ownership justifies extraction. Do not split solely because repository has many directories.
