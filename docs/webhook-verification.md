# Webhook Verification

> **Verification Status:** **Pending Verification.** FOSSBilling is not installed yet, and no webhooks or event hooks have been tested.

## Key Questions to Answer (Phase 3)

1. Does FOSSBilling natively emit outbound HTTP webhooks for billing/ticket events?
2. If not native, can a lightweight PHP module/extension in `php-connector/` subscribe to internal event hooks and dispatch signed HTTP POST payloads to `webhook-receiver/`?
3. What exact event names and payload schemas are passed to event hooks?
4. How should webhook authenticity be validated (e.g., HMAC signature using `WEBHOOK_SECRET`)?
5. What retry, timeout, and dead-letter behavior is needed so billing actions are never blocked by webhook failures?

## Planned Verification Matrix

| Capability | Status | Notes |
| --- | --- | --- |
| Native outbound webhook support | Pending Verification | To be checked against installed FOSSBilling version |
| Event hook listener via PHP connector | Pending Verification | Prototype planned in `php-connector/` |
| Payload schema capture (sanitized) | Pending Verification | Capture during Phase 3 sandbox testing |
| HMAC signature validation | Pending Verification | Using placeholder `WEBHOOK_SECRET` in local POC |
| Retry / non-blocking dispatch | Pending Verification | Ensure billing flow is not slowed or broken |

## Execution Log

No webhook or event hook tests have been executed yet.
