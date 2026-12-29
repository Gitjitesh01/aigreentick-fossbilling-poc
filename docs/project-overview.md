# Project Overview

## Summary

**Project Name:** AI GreenTick - FOSSBilling Integration (POC)  
**Repository:** `aigreentick-fossbilling-poc`  
**Current Phase:** Phase 1 — Project Initialization

This repository hosts an isolated Proof of Concept (POC) to validate integrating **FOSSBilling** billing/service notifications and support ticket workflows with **AI GreenTick** for WhatsApp communication.

## Goals

1. Integrate **authorized existing FOSSBilling installations** without replacing their billing system or requiring customer re-registration.
2. Fetch and map existing customers via REST APIs using **tenant ID**, **client ID**, **email**, **verified phone**, and **WhatsApp consent**.
3. Deliver equivalent **billing, expiry, renewal, and payment** notifications through the existing **AI GreenTick WhatsApp platform**.
4. Provide **two-way WhatsApp support ticket integration**.
5. Prioritize testing **BCC capture** and **sent-email logging** using local **Mailpit** and synthetic data only, while investigating email APIs and template parameters.
6. Prefer **allowlisted structured event hooks and REST APIs** for production (never forward authentication or password-reset emails).

## Customer Identity Mapping (Target)

| Field | Purpose | Status |
| --- | --- | --- |
| `tenant_id` | Isolates each authorized FOSSBilling installation in AI GreenTick | Pending Verification |
| `client_id` | Stable FOSSBilling customer reference | Pending Verification |
| `email` | Cross-check identifier from existing FOSSBilling record | Pending Verification |
| `verified_phone` | E.164 WhatsApp recipient verified for the tenant | Pending Verification |
| `whatsapp_consent` | Explicit opt-in flag before sending any WhatsApp message | Pending Verification |

## High-Level Architecture (Target POC)

```text
FOSSBilling (PHP + MariaDB)
   │
   ├── Event Hooks / PHP Connector (php-connector/)
   │         │
   │         ▼ (HTTP Webhook - Pending Verification)
   │   Webhook Receiver (Node.js / Express.js - webhook-receiver/)
   │         │
   │         ▼ (Transform & Map Payload)
   │   AI GreenTick Sandbox / Mock WhatsApp Endpoint
   │
   └── REST API (Pending Verification)
             ▲
             │ (Two-way support ticket replies & lookups)
   Webhook Receiver / Integration Service
```

## Boundaries & Security Constraints

- Strict isolation from the existing AI GreenTick codebase and infrastructure.
- Local/sandbox data and placeholder configuration values only.
- No production credentials, customer PII, or live WhatsApp sends during POC initialization.
- All untested capabilities are explicitly tracked as **Pending Verification**.
