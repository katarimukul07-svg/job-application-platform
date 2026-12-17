# ADR-006 — Public monorepo with branch-first change governance

- Date: 2026-12-17
- Issue: #13
- Status: recommended MVP baseline; subject to downstream validation (owner-directed workflow in ADR-006)

## Context
One initial repo is requested for documentation and future frontend, backend, AI, integrations, infrastructure and contracts. Owner requires branch history and a record of why each change occurs.

## Alternatives considered
Separate repos immediately; unrestricted direct writes to main; monorepo with explicit boundaries and governed merges.

## Decision
Keep one public monorepo with distinct folders. Every change originates on an issue branch, includes a record and changelog, is verified and fast-forwarded to main in the current design stage; no mandatory PR. Preserve source branches; revert on a new branch. No confidential data or secrets in public files; licensing is pending.

## Rationale
Low setup burden, synchronized contracts and auditable decisions; later extraction possible without premature distributed release management.

## Consequences and risks
Public visibility and main-write access carry exposure and governance risks. Rules are procedural until CI and repository settings enforce them. Never pretend branch protection is active; reconsider before multi-person or production code work.

## Revisit conditions
Revisit when independent ownership, contract/version maturity and releases justify separate repos, or when code/team expansion warrants server-side branch controls. No permission or visibility change authorized.
