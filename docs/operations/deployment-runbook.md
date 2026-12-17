# Deployment, operations and cost

Start small: web UI/API, background worker, managed Postgres/vector support, broker, private object storage, secrets and logging. Dev via Docker Compose; staging isolated and synthetic; production only with approval. Avoid unnecessary Kubernetes, multiple paid vendors and service decomposition.

Prior planning estimate: approximately $31–97/month for an early low-volume infrastructure setup; illustrative only, not a verified quote. Excludes AI variable usage, licensing, external job connectors, taxes, compliance, support and growth. Track actual costs per tenant/candidate/task, set budgets/quotas and alerts, measure before expanding. Re-evaluate current vendor pricing before procurement.

Release checklist: pinned dependencies, CI passes, migration reviewed/backed up, config and secrets provisioned privately, TLS, tenant test evidence, synthetic smoke test, rollback plan, approved deploy. No deployments from unreviewed public PRs. Keep staging and production keys separate.

Monitor API errors/latency, queue lag, dead letters, failed and unknown submissions, duplicate attempts, consent rejection, storage and model cost. Alert to owner; triage by blast radius. Keep correlation IDs across services without PII. For outage: halt new submissions where necessary, preserve queue, reconcile uncertain attempts first, validate consent on resume. Use safe retries with jitter and limits, never blindly replay external submissions. Backup schedule/restore exercise and incident log.

No cloud vendor, region or paid service provisioned yet. Decide after local MVP and requirements review.
