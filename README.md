# AI GreenTick - FOSSBilling Integration (POC)

Independent Proof of Concept (POC) repository for integrating **FOSSBilling** business notifications and support tickets with **AI GreenTick** for WhatsApp communication.

> **Current Phase:** Phase 1 — Project Initialization  
> **Status:** Initialized (no FOSSBilling installation, no production credentials, no deployment yet).

---

## Project Objectives

1. Integrate FOSSBilling business notifications with AI GreenTick for WhatsApp communication.
2. Validate FOSSBilling APIs, event hooks, and webhook capabilities.
3. Reuse existing billing and service notification data for WhatsApp automation.
4. Develop two-way support ticket management.
5. Validate the independent POC thoroughly before modifying the existing AI GreenTick application.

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
| Phase 1 | Project Initialization | Completed (pending review) |
| Phase 2 | Local Environment & FOSSBilling Sandbox Setup | Not Started |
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

Status checked on `2026-12-26`:

| Tool | Status | Notes |
| --- | --- | --- |
| Git | Installed | `git version 2.56.1.windows.2` |
| Node.js | Installed | `v26.15.1` |
| npm | Missing / Unverified | `npm --version` returned `NOT FOUND`; `npm.cmd --version` hung and was cancelled |
| Docker | Missing / Unverified | `NOT FOUND` |
| Docker Compose | Missing / Unverified | `NOT FOUND` (`docker-compose` and `docker compose`) |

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
