# Security and privacy baseline

Threats: tenant ID spoofing, insider misuse, candidate duplication leakage, invite interception, prompt injection, unsafe external submission, abusive usage, cross-tenant object leakage, dependency and credential compromise. No production access until control tests pass.

Controls: MFA-capable identity provider, least-privilege roles, server-derived membership, scoped consent with revocation, tenant-aware RLS and queries, signed short-lived object URLs, encrypted transport and storage, secret manager, rotation, bounded service accounts, audit trails, dependency scanning and rate limits. Never commit real personal data, API keys or browser sessions.

Global candidate identity must not expose one tenant's recruiters, clients, job history or documents to others. Conflict service returns only necessary status; authorized neutral reviewers access necessary evidence and record resolution. Candidate informed choice is central; don't assign exclusivity automatically. Define appeal and review workflow with counsel before pilot.

Collect minimal job-relevant information, permit correction/export/deletion requests, document purposes and retention, suppress personal info in telemetry, and restrict subprocessors. Separate dev, test and production accounts and backups. Candidate data and consent records stay outside this public repo.

Employment and privacy implications require jurisdiction-specific professional review before production/pilot, including recruiting, candidate representation, automated-decision rules, retention and platform terms. This document is engineering baseline, not legal advice or a claim of regulatory compliance.

Response procedure: contain, disable connector or queue, preserve necessary evidence, assess scope, notify authorized owners and affected parties as required by applicable obligations, remediate and retest. Test restore and revocation races.
