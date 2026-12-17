# MVP acceptance baseline — PROD-01

Design baseline; tests below are specifications, not executed runtime tests. Existing PRD scope is confirmed; detailed acceptance rules below are proposed implementation refinements.

| ID | Accountable role | Acceptance scenario |
|---|---|---|
| P01 | Tenant admin | Invite staff with a scoped role; another tenant's record is inaccessible even with a known ID; revoked staff cannot act. |
| P02 | Candidate | Verify invite and record consent scope/version; revoke consent and reject subsequent submission attempts. |
| P03 | Conflict reviewer | Overlapping representation enters restricted review; neither recruiter sees the competing tenant identity; resolution is audited. |
| P04 | Recruiter | Import a permitted listing with source and timestamp; repeated import does not duplicate it; stale listings are flagged. |
| P05 | Recruiter | Match explains evidence, missing qualifications and uncertainty; protected attributes are excluded from scoring. |
| P06 | Candidate and recruiter | Draft is versioned and traceable to verified facts; unsupported credentials are rejected; edits invalidate approval of the prior payload. |
| P07 | Candidate | Approve a specific payload; repeated delivery cannot create a duplicate application; unknown outcomes are reconciled before retry; manual fallback is available. |
| P08 | Recruiter | View tenant-scoped application history, status, errors and outcomes; unknown status is not presented as success. |
| P09 | Tenant admin | Export tenant-scoped audit events with actor, purpose, timestamp and correlation ID; secrets and other tenants' records are excluded. |
| P10 | Tenant admin | Attribute usage and cost to tenant; enforce configured quotas; manual billing remains the MVP boundary. |

## Release boundaries
US IT, invite-only B2B pilot; synthetic data first. No autonomous submission without candidate approval, unauthorized automation, fabricated experience, automated interview participation or self-service billing. Real candidate pilot requires consent, legal/privacy review and operational readiness.

## Proposed release gate
All P01–P10 acceptance scenarios pass in a controlled environment; cross-tenant access and consent-revocation negative tests pass; unresolved submission outcomes are reconciled or explicitly surfaced. No runtime tests have been run for this design issue.

## Open owner decisions
conflict review SLA and escalation; permitted job sources and contracts; consent and audit retention; quota defaults; detailed UX and branding; legal review. Hosting, identity provider, AI models and exact runtime versions remain separate architecture decisions. Do not treat these as approved.

## Owner-directed deferral (2026-12-17)
Subscription pricing and pilot sample size/success metrics are deferred until the MVP is developed, before a real-user pilot. Engineering acceptance and security gates remain required.
