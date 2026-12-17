# Test and pilot plan

Stage A: synthetic candidates, job records and fictional tenant names; mock integrations only. Stage B: internal end-to-end sandbox and authorized staging sources. Stage C: small pilot with real candidates only after informed documented consent, access controls, approved terms and operational readiness. Candidate participation is voluntary; no real data in public code, logs or fixtures.

Coverage:
- Unit: schemas, transitions, matching evidence, approval hash.
- Integration: migrations, RLS, outbox, broker redelivery, duplicate jobs, concurrent claims.
- E2E: invitations, consent, conflicts, search, review, tracking, revoke.
- Failure: crash between external action and local commit, timeout after remote acceptance, broker outage, retries, replay, expired consent, duplicate payload.
- Security: cross-tenant API/object test, privilege escalation, injection, secret scanning, PII logging checks.
- AI: factuality, missing evidence abstention, output validation, prompt injection and fairness checks.
- UX: keyboard and screen-reader workflows, mobile layout, clear review/confirmation.
- Performance: seed realistic synthetic job and candidate volumes; measure latency and queue lag.

Pilot baseline compare time per application, errors, duplicates, candidate approval ratio, verified submissions, unknown outcomes and cost per active candidate. Suggested initial release gates: zero cross-tenant leakage, zero unauthorized real submissions, zero duplicate external submissions in fault-test matrix, 100% traceability for approved action attempts. Quality and performance thresholds to be agreed with design partners. Disable live integration when any safety gate fails.

Keep test evidence with version and run ID; private pilot records remain in approved storage. Rollback: disable adapters, pause new work, reconcile uncertain attempts, restore or migrate safely, communicate to authorized partners.
