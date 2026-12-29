# API Verification

> **Verification Status:** Official documentation reviewed on `2026-12-26`. Documented features are marked **Documented - Runtime Verification Pending**. No API requests have been executed yet (FOSSBilling is not installed).
>
> **Reference:** `https://docs.fossbilling.org/extensions-and-development/api/`

## Documented REST API Access & Authentication

| Area | Documented Behavior | Status |
| --- | --- | --- |
| Guest API (`/api/guest/...`) | Public endpoints require no auth. Sensitive guest operations (`client/login`, `client/create`, `staff/login`, `cart/add_item`, `cart/remove_item`, `cart/apply_promo`) require a session cookie + session-bound CSRF token. | Documented - Runtime Verification Pending |
| Client & Admin API (`/api/client/...`, `/api/admin/...`) | Server-to-server calls use **HTTP Basic Authentication** over HTTPS: HTTP user `client` or `admin`, HTTP password = profile **API Key**. CSRF tokens are **not** required for API-key auth. | Documented - Runtime Verification Pending |
| Browser Session Calls | Internal client/admin calls use native session cookies and require a matching CSRF token (`CSRFToken` JSON body/form/query param or `X-CSRF-Token` header; handled automatically by `fossbilling.js` / `api.js`). | Documented - Runtime Verification Pending |

## Target Capabilities to Verify (Phase 3)

| Area | Endpoint / Capability | Auth Method | Status | Notes |
| --- | --- | --- | --- | --- |
| Authentication | Admin & Client API key auth over HTTPS / local sandbox | HTTP Basic Auth (`admin`/`client` + API key) | Documented - Runtime Verification Pending | Test against local FOSSBilling sandbox |
| Clients | Fetch/map existing customers (`tenant_id`, `client_id`, `email`, `verified_phone`, `whatsapp_consent`) | Admin API (Basic Auth) | Pending Verification | No customer re-registration; verify phone & consent storage |
| Email / Logging | Email APIs, sent-email logging & template parameter access | Admin API (Basic Auth) | Pending Verification | Investigate alongside local Mailpit BCC capture |
| Invoices | List/get invoices, expiry, renewal & payment status | Admin API (Basic Auth) | Pending Verification | Confirm fields for billing alerts |
| Orders / Services | List/get order status & metadata | Admin API (Basic Auth) | Pending Verification | Confirm activation/suspension/renewal fields |
| Support Tickets | List/get tickets | Admin / Client API | Pending Verification | Required for ticket tracking |
| Support Tickets | Two-way create ticket / post reply operations | Admin / Client API | Pending Verification | Required for two-way ticket sync |
| Error Handling | Rate limits, status codes, error format | TBD | Pending Verification | Record real responses in `api-testing/` |

## Artifacts Location

- Postman collections & templates: `postman/`
- Ad-hoc request scripts and sanitized sample payloads: `api-testing/`

## Execution Log

No API tests have been executed yet.
