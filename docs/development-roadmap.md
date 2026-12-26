# Development Roadmap

> **Note:** Only Phase 1 is active. Do not begin Phase 2 until Phase 1 is reviewed and approved and required prerequisites are resolved.

## Phase Overview

### Phase 1 — Project Initialization *(Current)*
- Inspect workspace and Git repository.
- Verify availability of Git, Node.js, npm, Docker, and Docker Compose.
- Document missing/unverified prerequisites.
- Scaffold clean directory structure and `.gitkeep` placeholders.
- Create `README.md`, `.gitignore`, `.env.example`, and initial `docs/`.

### Phase 2 — Local Environment & FOSSBilling Sandbox Setup *(Not Started)*
- Resolve missing/unverified prerequisites (`npm`, `Docker`, `Docker Compose`).
- Define local `docker-compose.yml` for FOSSBilling and MariaDB.
- Start isolated sandbox using placeholder/local-only credentials.
- Document local setup and teardown commands.

### Phase 3 — FOSSBilling API, Hook & Webhook Verification *(Not Started)*
- Test FOSSBilling Admin/Client/Guest API authentication and key endpoints.
- Document available FOSSBilling event hooks and payload structures.
- Verify whether outbound webhooks exist natively or require a PHP connector/extension.
- Store Postman collections in `postman/` and scripts/payloads in `api-testing/`.

### Phase 4 — Notification Mapping & Webhook Receiver Prototype *(Not Started)*
- Finalize event-to-WhatsApp template mapping in `docs/notification-mapping.md`.
- Implement Node.js / Express.js receiver in `webhook-receiver/`.
- Implement PHP connector/hook forwarder in `php-connector/` if required.
- Add mock AI GreenTick WhatsApp delivery logging (no production sends).

### Phase 5 — Two-Way Support Ticket Integration Prototype *(Not Started)*
- Prototype inbound FOSSBilling ticket creation/reply forwarding to WhatsApp.
- Prototype simulated inbound WhatsApp reply posting back into FOSSBilling tickets.
- Verify idempotency, error handling, and audit logging.

### Phase 6 — Validation, Testing & Integration Recommendation *(Not Started)*
- Add automated tests in `tests/` and record actual execution results.
- Summarize POC findings, limitations, security review, and recommended integration plan.
