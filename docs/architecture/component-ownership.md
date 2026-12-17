# Component and logical ownership map

These are responsibilities, not hired teams or individual assignments. Initial owner retains decision authority; one developer can own multiple boundaries. Domain public services and versioned contracts are the integration seam; no module accesses another module's private persistence implementation directly.

| Boundary | Logical owner | Owns | Interface / extraction trigger |
|---|---|---|---|
| frontend/ | UI engineering | candidate/recruiter/admin screens, UX | typed OpenAPI client; independent release needs |
| backend/identity | platform/security | membership, invitations, identity references | authenticated principal and tenant context |
| backend/candidates | domain engineering | profiles, representation, consent, conflict review | scoped candidate/consent services and events |
| backend/jobs | ingestion engineering | job source registry, normalized jobs, provenance | discovery and search contracts |
| backend/applications | workflow engineering | draft, approval, application identity, attempts, outbox | state transitions, commands, event envelope |
| backend/workers | workflow engineering | queue leases, dispatch, retry, reconciliation | durable commands; independent workload scale |
| backend/audit_usage | platform operations | audit metadata, usage and quota | authorized event view and metering |
| ai/ | AI engineering | prompts, task schema, evaluation, evidence-linked drafts | provider gateway; independent model scaling/ownership |
| integrations/ | integration engineering | permission-gated source and submission adapters | discovery/prepare/submit/reconcile interface |
| packages/contracts/ | shared architecture | API/events/task contract versions | backward compatibility, versioned packages |
| infrastructure/ | DevOps/SRE | deployment, secrets, queues, DB and CI | environment-specific config; independent lifecycle |
| tests/ | quality engineering | synthetic fixtures, contract, fault, isolation and E2E suites | shared test gates and traceability |

The API owns business authorization and the application state machine; no UI or AI component authorizes external actions. PostgreSQL owns durable state; object store owns private bytes; broker signals work and is not the record of outcomes. Global identity uses a restricted service; tenant modules receive only scoped references/status. Schema ownership and privileges will be elaborated in DATA-01 and SEC-01.
