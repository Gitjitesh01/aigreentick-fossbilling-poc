# Development Roadmap

> **Note:** Only Phase 1 is active. Do not begin Phase 2 until Phase 1 is reviewed and approved and required prerequisites are resolved.

## Phase Overview

### Phase 1 — Project Initialization *(Current)*
- Inspect workspace and Git repository.
- Verify availability of Git, Node.js, npm, Docker, and Docker Compose.
- Document missing/unverified prerequisites.
- Scaffold clean directory structure and `.gitkeep` placeholders.
- Create `README.md`, `.gitignore`, `.env.example`, and initial `docs/`.

### Phase 2 — Local Environment & FOSSBilling Sandbox Setup *(Completed — Runtime Setup Verified)*
- Verified WSL `3.0.5.0` / Ubuntu 24.04 LTS, Docker Engine `29.10.2`, Docker Compose `v5.8.1`.
- Configured `docker/docker-compose.yml` for FOSSBilling (`0.8.9`), MariaDB (`lts`), and Mailpit (`latest`) with loopback-only host ports (`127.0.0.1:8080`, `127.0.0.1:8025`) and named volumes.
- Verified admin login, `INR` default currency (base rate `1`), cron execution (guest cron `OFF`), installer removal, `config.php` (`644 www-data:www-data`), local SMTP (`mailpit:1025`), and `EMAIL-001` Mailpit capture.
- Recorded observed Docker image digests in `README.md` and `docs/daily-progress.md`.
- Note: Windows `npm` remains missing/unverified for future Node.js phases.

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
