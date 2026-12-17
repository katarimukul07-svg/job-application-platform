# Job Application Platform

A B2B, multi-tenant platform for staffing and candidate-marketing firms, initially serving US IT recruiting workflows. The aim is to reduce repetitive application work while preserving candidate consent, application accuracy, tenant confidentiality, and traceability.

**Status:** documentation and architecture baseline; no production implementation or live submission capability yet.

## Start here
- [Business plan](docs/business/business-plan.md)
- [Product requirements](docs/product/PRD.md)
- [Architecture](docs/architecture/system-design.md)
- [Architecture decision records](docs/architecture/adr/README.md)
- [Branch and merge policy](docs/governance/git-workflow.md)
- [Change log](CHANGELOG.md)
- [Data model](docs/architecture/data-model.md)
- [API contracts](docs/architecture/api-contracts.md)
- [AI and automation design](docs/architecture/ai-automation.md)
- [Security and privacy](docs/security/security-privacy.md)
- [Development plan](docs/engineering/development-plan.md)
- [Testing and pilot](docs/engineering/testing-pilot.md)
- [Operations and cost](docs/operations/deployment-runbook.md)
- [Decisions and risks](docs/governance/decisions-risks.md)

## Monorepo boundaries

| Path | Responsibility |
|---|---|
| frontend/ | Next.js and TypeScript user interfaces |
| backend/ | FastAPI domain services, API and workers |
| ai/ | Provider-neutral AI gateway, prompts, evaluation |
| integrations/ | Authorized job-source and submission adapters |
| infrastructure/ | Local containers, deployment and CI/CD |
| packages/contracts/ | Versioned interface schemas |
| tests/ | Integration, security, browser and acceptance suites |
| docs/ | Business, product, architecture and operating documents |

Each boundary may become an independently owned repository after contracts, deployment needs and team ownership stabilize. The MVP is a modular monolith, not distributed microservices.

## Public repository rules
No actual candidate profiles, resumes, credentials, client lists, proprietary posting datasets, session cookies, or private pilot results. Use synthetic fixtures. No application is sent without authorization and review. No license is granted by a license file at this stage; licensing remains a decision.
