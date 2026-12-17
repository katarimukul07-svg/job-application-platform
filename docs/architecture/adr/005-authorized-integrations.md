# ADR-005 — Permission-gated adapters and manual handoff

- Date: 2026-12-17
- Issue: #13
- Status: recommended MVP baseline; subject to downstream validation (owner-directed workflow in ADR-006)

## Context
Job discovery and application tracking require source-specific access and verifiable outcomes.

## Alternatives considered
Undifferentiated universal browser automation; official APIs only with no fallback; permitted adapters and manual handoff.

## Decision
Use a permission registry and stable discover, normalize, prepare, submit, reconcile interfaces. Official/contractually authorized sources preferred; synthetic mock by default. Playwright only in authorized contexts; manual handoff when permitted integration unavailable. No CAPTCHA/anti-bot evasion or undisclosed submission.

## Rationale
Allows diverse sources without promising unavailable integrations, separates workflow from external contracts and protects consent.

## Consequences and risks
Vendor changes, access restrictions and unknown outcomes. Treat remote evidence as untrusted; use adapter contract tests, permissions, rate limits, signature verification where relevant and manual reconciliation.

## Revisit conditions
Revisit only after source agreement, documented scope, capability and assurance review; no live connector or commercial commitment from this ADR.
