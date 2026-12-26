# Project Overview

## Summary

**Project Name:** AI GreenTick - FOSSBilling Integration (POC)  
**Repository:** `aigreentick-fossbilling-poc`  
**Current Phase:** Phase 1 — Project Initialization

This repository hosts an isolated Proof of Concept (POC) to validate integrating **FOSSBilling** billing/service notifications and support ticket workflows with **AI GreenTick** for WhatsApp communication.

## Goals

1. Integrate FOSSBilling business notifications with AI GreenTick for WhatsApp communication.
2. Validate FOSSBilling APIs, event hooks, and webhook capabilities in an isolated sandbox.
3. Reuse existing billing and service notification payloads for WhatsApp message automation.
4. Design and validate a two-way support ticket management workflow.
5. Produce validated findings and a reusable design before touching the existing AI GreenTick application.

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
