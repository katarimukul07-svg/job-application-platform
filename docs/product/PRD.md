# Product requirements — v0.1

## Confirmed scope
B2B tenant workspaces; US IT first; invite-only candidates; one candidate identity/account; detect overlapping representation and resolve neutrally. Low-cost, easy-to-maintain architecture. Test with synthetic profiles before real consenting candidates.

## Roles and stories
- Tenant admin invites staff and sets policies, quotas and roles.
- Recruiter invites a candidate, gathers authorized information, discovers relevant jobs, drafts tailored documents, requests approval and tracks results.
- Candidate accepts invite, controls representation and consent, verifies profile and factual claims, approves or declines a specific proposed submission.
- Conflict reviewer handles restricted conflict cases neutrally, with no cross-tenant portfolio exposure.
- Platform operator maintains integrations and incident response; operational access is limited and audited.

## MVP capabilities
| ID | Capability | Acceptance |
|---|---|---|
| P01 | Onboarding and RBAC | tenant invites; access denied across organizations |
| P02 | Candidate identity and consent | invite verification; consent scope, status and revocation recorded |
| P03 | Representation conflict | flag overlapping claims; neutral review without disclosing competitor details |
| P04 | Job discovery | source provenance, deduplication, permission and freshness |
| P05 | Job matching | explain evidence, uncertainty and missing qualifications; no protected-attribute scoring |
| P06 | Resume tailoring | versioned draft; no invented credentials; candidate/recruiter approval |
| P07 | Application workflow | durable status, approved payload, idempotency, manual fallback |
| P08 | Tracking | application timeline, outcomes, errors and dashboards |
| P09 | Auditing | actor, purpose, timestamp and action correlation; export per tenant |
| P10 | Usage | track per-tenant cost and quotas; billing initially manual |

## Lifecycle
Candidate invited → identity verified → scoped representation consent → profile ready → job matched → draft → review → approved → submitted via permitted integration or manual handoff → verified/unknown/failed → tracked. Revocation prevents new actions. Failed and unknown outcomes require classification and reconciliation before retries.

## Later scope
Skills assessments, coding challenges, profile evidence, interview preparation, advanced analytics, integrations, additional industries and self-service billing. No impersonation, fake experience or automated interview participation. No bypass of platform restrictions or candidate visibility controls.

## Not settled
Detailed UX, conflict-review SLA, job-source contracts, candidate consent retention, exact pricing, pilot thresholds, final branding and legal review.

See [MVP acceptance baseline](mvp-acceptance.md) for role ownership, release gates and test scenarios.
