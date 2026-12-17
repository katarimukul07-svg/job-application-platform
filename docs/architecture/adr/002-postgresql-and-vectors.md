# ADR-002 — PostgreSQL with derived embeddings

- Date: 2026-12-17
- Issue: #13
- Status: recommended MVP baseline; subject to downstream validation (owner-directed workflow in ADR-006)

## Context
Durable application, tenant, approval and consent state requires transactional integrity and evidence; match search may use vectors.

## Alternatives considered
Relational-only search; separate vector service; PostgreSQL plus pgvector.

## Decision
Use PostgreSQL as record of truth, relational constraints and tenant-scoped indexes; add pgvector-derived representations only when they improve matching. Keep source, versions and consent linkage; vectors are rebuildable.

## Rationale
Reduces systems to operate; allows initial lexical/structured matching and benchmark against semantic search.

## Consequences and risks
Vector performance, indexes and migration cost depend on workload. Protect vectors as sensitive derived data; when permission ends, remove or restrict according to retention policy. Benchmark quality and latency before production.

## Revisit conditions
Revisit dedicated embedding service/search database if measured volume, latency, quality or isolation fails agreed targets; exact DB and extension versions are downstream validation.
