# ADR-007 — Tenant-scoped authorization and minimal shared identity

- Date: 2026-12-17
- Issue: #13
- Status: recommended MVP baseline; subject to downstream validation (owner-directed workflow in ADR-006)

## Context
One invite-only candidate identity may have overlapping representation by separate businesses. Cross-tenant data cannot be disclosed.

## Alternatives considered
Separate DB per tenant; isolated schema per tenant; shared DB with restricted identity service and row-level controls.

## Decision
Use shared DB initially with tenant-aware authorization, tenant_id constraints and RLS as defense in depth, isolated private object grants and scoped worker context. Keep global identity identifiers/dedup operations in a restricted module; tenant receives minimum conflict status. Candidate control and neutral review are policy gates; do not auto-assign exclusivity.

## Rationale
Supports shared identity and avoids per-tenant operational overhead while defining explicit boundaries.

## Consequences and risks
RLS misconfiguration, privileged accounts, vector/object leakage and race conditions. Separate privileges, test API/DB/object/worker isolation, avoid raw PII in logs and enforce scoped grant/revocation. Policy and retention need qualified review before real pilot.

## Revisit conditions
Revisit DB-per-tenant or isolated schema if contractual, compliance, blast-radius or measured scale requirements demand isolation; authorization behavior must not depend on UI.
