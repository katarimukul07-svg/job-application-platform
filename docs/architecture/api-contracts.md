# API and integration contracts

Version prefix /api/v1. JSON and OpenAPI generated from server types. Every tenant-scoped request is authenticated and tenant membership authorized on the server. Errors contain code, message, correlation_id; no private resource leakage. Paginate collections and use opaque identifiers.

| Endpoint | Purpose |
|---|---|
| POST /tenants/{tenant}/invites | invite authorized staff or candidates |
| POST /invitations/{token}/accept | consume single-use bounded invitation |
| POST /candidates/{id}/consents | record candidate-approved scoped consent |
| POST /consents/{id}/revoke | deny future actions and cancel queued work where feasible |
| GET /tenants/{tenant}/conflicts | minimal authorized conflict status |
| GET /jobs | filtered authorized job view |
| POST /matches | enqueue evidence-based matching |
| POST /applications | create a candidate/job draft |
| POST /applications/{id}/documents | prepare versioned factual drafts |
| POST /applications/{id}/approvals | approve exact payload version |
| POST /applications/{id}/submit | enqueue approved authorized submission |
| GET /applications/{id}/attempts | state and evidence |
| GET /audit | tenant-authorized event view |

POST mutation requests carry an Idempotency-Key where applicable; same key and different payload returns conflict. Submission requires valid consent, actor permission and exact approved payload hash; 202 indicates queued, not successful. State transitions are validated. Callbacks use verified signatures, replay protection and dedup keys.

Connector contract: discover(filters, cursor), normalize(raw), prepare(application), submit(approved_payload, idempotency_key), reconcile(external_ref or correlation key). Access is conditional on documented permission; no CAPTCHA bypass, account sharing, scraping restricted sources, or simulated interviews.

Event envelope: schema_version, event_id, tenant_id, event_type, entity_id, occurred_at, correlation_id, payload_ref. Avoid PII in event bodies. Contract changes require backward compatibility or new version.
