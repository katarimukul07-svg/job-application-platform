# ADR-004 — Provider-neutral AI gateway and factual evidence

- Date: 2026-12-17
- Issue: #13
- Status: recommended MVP baseline; subject to downstream validation (owner-directed workflow in ADR-006)

## Context
AI assists extraction, matching, document drafting and form preparation, but is not an authority for approval or employment decisions.

## Alternatives considered
Single provider direct calls; per-feature model wrappers; provider-neutral typed task gateway.

## Decision
Use explicit structured task/result schemas, versioned prompts, evidence, model/provider metadata, budget and uncertainty. Mock first; route only approved minimal inputs. Human review and backend authorization determine permissible action; no protected trait inference or fabricated credentials.

## Rationale
Permits evaluation, cost comparison, substitution and deterministic tests without hardcoding a vendor.

## Consequences and risks
Provider output can be wrong, biased, unavailable or manipulated by untrusted content. Validate schema and evidence, abstain on missing information, restrict external actions and audit without leaking PII.

## Revisit conditions
Select provider/model only after synthetic evaluation, privacy and commercial review, cost budget and latency measurement; reconsider per-task when evidence warrants.
