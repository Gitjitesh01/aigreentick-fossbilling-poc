# AI GreenTick - FOSSBilling Integration (POC)

Independent Proof of Concept (POC) repository for integrating **FOSSBilling** business notifications and support tickets with **AI GreenTick** for WhatsApp communication.

> **Current Phase:** Phase 1 — Project Initialization  
> **Status:** Initialized (no FOSSBilling installation, no production credentials, no deployment yet).

---

## Project Objectives

1. Integrate authorized existing FOSSBilling installations with **AI GreenTick** without replacing their billing system or requiring customer re-registration.
2. Fetch and map existing customers through REST APIs using **tenant ID**, **client ID**, **email**, **verified phone**, and **WhatsApp consent**.
3. Deliver equivalent **billing, expiry, renewal, and payment** notifications through the existing AI GreenTick WhatsApp platform.
4. Provide **two-way WhatsApp support ticket integration**.
5. Validate FOSSBilling APIs, email capture/logging (local Mailpit + synthetic data), allowlisted event hooks, and webhook capabilities in an isolated POC before modifying the existing AI GreenTick application.

## Scope

### In Scope (POC)
- Local, isolated FOSSBilling + MariaDB sandbox setup via Docker Compose (planned for a later phase).
- API, event hook, and webhook capability verification.
- Notification mapping between FOSSBilling events and WhatsApp templates.
- Prototype webhook receiver (Node.js / Express.js) and PHP connector/extension hooks.
- Prototype two-way support ticket sync flow.
- API testing collections (Postman) and automated POC tests.

### Out of Scope
- Accessing or modifying the existing AI GreenTick production application.
- Using production data, real customer records, or live credentials.
- Deploying to staging or production environments.

## Technology Stack

- **Runtime & Backend:** Node.js, Express.js, JavaScript
- **Integration / Billing:** PHP, FOSSBilling
- **Database:** MariaDB
- **Containers:** Docker Compose
- **API Testing:** Postman
- **Version Control:** Git & GitHub

## Project Phases

| Phase | Name | Status |
| --- | --- | --- |
| Phase 1 | Project Initialization | Completed |
| Phase 2 | Local Environment & FOSSBilling Sandbox Setup | Completed (runtime setup verified) |
| Phase 3 | FOSSBilling API, Hook & Webhook Verification | Not Started |
| Phase 4 | Notification Mapping & Webhook Receiver Prototype | Not Started |
| Phase 5 | Two-Way Support Ticket Integration Prototype | Not Started |
| Phase 6 | End-to-End Validation, Testing & Integration Recommendation | Not Started |

## Repository Structure

```text
aigreentick-fossbilling-poc/
├── .env.example                    # Placeholder environment variables
├── .gitignore                      # Git exclusions (secrets, deps, logs, DB files)
├── README.md                       # Project overview and quick reference
├── api-testing/                    # Future API testing scripts and payloads
├── docker/                         # Future Docker Compose & container configs
├── docs/                           # Project documentation
│   ├── api-verification.md
│   ├── daily-progress.md
│   ├── development-roadmap.md
│   ├── notification-mapping.md
│   ├── project-overview.md
│   ├── support-ticket-integration.md
│   └── webhook-verification.md
├── php-connector/                  # Future PHP hook/module connector for FOSSBilling
├── postman/                        # Future Postman collections and environments
├── tests/                          # Future automated unit/integration tests
└── webhook-receiver/               # Future Node.js / Express.js webhook receiver
```

## Getting Started (Current Phase)

Only **Phase 1 (Project Initialization)** is active. Dependency installation, FOSSBilling setup, and Docker Compose startup are **pending** until missing prerequisites are resolved and Phase 2 is approved.

1. **Clone the repository and enter the directory:**
   ```bash
   git clone <repository-url>
   cd aigreentick-fossbilling-poc
   ```
2. **Verify your active branch and repository status:**
   ```bash
   git branch -a
   git status
   ```
3. **Verify local prerequisites:**
   ```bash
   git --version
   node --version
   npm --version
   docker --version
   docker compose version
   ```
4. **Environment file (optional preparation for later phases):**
   - Copy `.env.example` to `.env` when ready for local sandbox configuration (never commit `.env` or use production credentials).

## Prerequisites

Verified environment on `2026-12-26`:

| Component / Tool | Status | Notes |
| --- | --- | --- |
| Windows Host | Verified | Windows 11 + WSL `3.0.5.0` |
| Linux Distro | Verified | Ubuntu 24.04 LTS (WSL 2) |
| Git | Installed | `git version 2.56.1.windows.2` (Windows) |
| Node.js | Installed | `v26.15.1` (Windows) |
| npm | Missing / Unverified (Windows) | `npm --version` returned `NOT FOUND`; `npm.cmd --version` hung and was cancelled |
| Docker Engine | Verified (Ubuntu WSL) | `29.10.2` (Docker service active; `hello-world` passed; run with `sudo`; no Docker Desktop) |
| Docker Compose | Verified (Ubuntu WSL) | `v5.8.1` (run with `sudo docker compose`) |
| FOSSBilling | Running (Verified) | `0.8.9` (`127.0.0.1:8080`, admin login successful) |
| MariaDB | Running (Verified) | `mariadb:lts` (internal Docker network) |
| Mailpit | Healthy (Verified) | `axllent/mailpit:latest` (`127.0.0.1:8025`, SMTP `mailpit:1025`) |

## Local FOSSBilling Sandbox Setup (WSL 2 / Ubuntu)

Reference: `https://docs.fossbilling.org/getting-started/docker/`

From inside **Ubuntu 24.04 LTS (WSL 2)**:

```bash
# 1. Navigate to the docker directory (Windows D:\ maps to /mnt/d)
cd /mnt/d/AI-GreenTick-Workspace/aigreentick-fossbilling-poc/docker

# 2. Create local env file from placeholder template and set a local dummy password
cp .env.example .env
# Edit .env with a local-only password (never commit docker/.env)

# 3. Validate the Compose configuration
sudo docker compose config

# 4. Pull official images and start the sandbox (bound only to 127.0.0.1:8080)
sudo docker compose up -d

# 5. Check container status and record exact image versions/digests for reproducibility
sudo docker compose ps
sudo docker images --digests fossbilling/fossbilling mariadb
```

### Observed Docker Images & Digests (Phase 2)

| Image | Tag | Size | Digest |
| --- | --- | --- | --- |
| `fossbilling/fossbilling` | `latest` | `949 MB` | `sha256:2087eaaa064837fd2d6bd8bf6f42cb23b612c0156546eb3cd5e74677c29e8707` |
| `mariadb` | `lts` | `466 MB` | `sha256:b34e1f2b9d369e43e98f3345357ad009bbbe05ccba97c83f1ee616b6f614d021` |
| `axllent/mailpit` | `latest` | `54 MB` | `sha256:1f1a10999bb1ff72519f4d2693b1e08d878dd90f3beeb6abb5ecf1889f960721` |

*Recorded as observed; `docker/docker-compose.yml` was not modified.*

### Verified Sandbox Runtime Configuration (Phase 2)

- **Currency:** `INR` default currency, base rate `1`.
- **Company details:** Configured locally for POC sandbox (no production data).
- **Cron:** Recent execution verified; **Guest cron access:** `OFF`.
- **Security:** Installer directory removed; `config.php` permissions `644 www-data:www-data`.
- **Email / Mailpit:**
  - *UI-verified:* Queue limit `0`, max time `5 min`, retry limit `5`, logging `off`, default transport `SendMail`, alternatives `SMTP`, `SendGrid`, and `Custom`.
  - *Runtime-tested:* SMTP configured to `mailpit:1025` (local delivery only, no external relay); `EMAIL-001` test email captured successfully in Mailpit.
- **Pending Verification (Phase 3+):** Saved pricing, API calls, BCC/sent-email capture, email APIs, business-event emails, support ticket operations, event hooks, webhooks, and WhatsApp delivery.
- **Security Policy:** Do **not** forward authentication or password-reset emails. Prefer allowlisted structured event hooks and REST APIs for production.
- **Status Snapshot (`2026-12-29`):** Previous commit `39e3169`. FOSSBilling, MariaDB, and Mailpit containers verified running for 2 days; Mailpit healthy. Previously verified: client creation, welcome email, product creation, and addon creation.

## Security Guidelines

- Never commit `.env` files, API keys, tokens, or credentials.
- Use `.env.example` with placeholder values only.
- Do not use production data or connect to the existing AI GreenTick application.
- Do not commit database dumps, local volumes, or runtime logs.

## Documentation

- [Project Overview](docs/project-overview.md)
- [Development Roadmap](docs/development-roadmap.md)
- [Notification Mapping](docs/notification-mapping.md)
- [API Verification](docs/api-verification.md)
- [Webhook Verification](docs/webhook-verification.md)
- [Support Ticket Integration](docs/support-ticket-integration.md)
- [Daily Progress](docs/daily-progress.md)
