# Backend
Planned FastAPI modular monolith with modules for identity, tenancy, candidates, consent, conflicts, jobs, matches, documents, approvals, applications, audit and usage. PostgreSQL + pgvector as source of truth; workers via Celery with Redis/Valkey. Keep transactions, idempotency and ownership boundaries explicit. No service code yet.
