# Webhook Verification

> **Verification Status:** Official Event Hooks documentation reviewed on `2026-12-26`. Documented hook mechanisms are marked **Documented - Runtime Verification Pending**. **Universal outbound HTTP webhooks remain Pending Verification.** FOSSBilling is not installed yet, and no hooks or webhooks have been executed.
>
> **Reference:** `https://docs.fossbilling.org/extensions-and-development/event-hooks/`

## Documented Event Hook System

- Core hook naming patterns: `onBefore{Action}`, `onAfter{Action}`, and global listener `onEveryEvent`.
- Custom FOSSBilling modules listen to hooks via public static handler methods in the module's `Service.php`.
- **Documented hook families** (all **Documented - Runtime Verification Pending**):
  - **Clients (Admin):** `onBeforeAdminClientCreate`, `onAfterAdminClientCreate`, `onBeforeAdminCreateClient`, `onAfterAdminCreateClient` (use `onAfterAdminCreateClient` when the new client ID is required), `onBefore/onAfterAdminClientUpdate`, `onBefore/onAfterAdminClientDelete`, `onBefore/onAfterAdminClientPasswordChange`.
  - **Orders (Admin):** `onBefore/onAfterAdminOrderActivate`, `onBefore/onAfterAdminOrderCancel`, `onBefore/onAfterAdminOrderCreate`, `onBefore/onAfterAdminOrderDelete`, `onBefore/onAfterAdminOrderRenew`, `onBefore/onAfterAdminOrderSuspend`, `onBefore/onAfterAdminOrderUncancel`, `onBefore/onAfterAdminOrderUnsuspend`, `onBefore/onAfterAdminOrderUpdate`, `onBefore/onAfterAdminBatchSuspendOrders`.
  - **Invoices (Admin):** `onBeforeAdminInvoiceApprove`, `onAfterAdminInvoiceApprove`, `onBeforeAdminInvoiceDelete` (plus subscription/transaction lifecycle hooks to verify at runtime).
  - **Support / Helpdesk:** Unified client/guest support ticket event hooks — exact hook names and payloads to verify at runtime.

## Production Strategy & Exclusions

- **Preferred production approach:** Allowlisted structured event hooks (`Service.php`) and REST APIs — do not rely on unparsed email forwarding in production.
- **POC evaluation priority:** Test BCC capture and sent-email logging locally in Mailpit (synthetic data only) and inspect email APIs / template parameters.
- **Security exclusion:** Do **not** forward authentication or password-reset emails.

## Key Questions to Answer (Phase 3)

1. Does FOSSBilling natively emit universal outbound HTTP webhooks for billing/ticket events?
2. If not native, can a lightweight PHP module/extension in `php-connector/` subscribe to internal event hooks (via `Service.php`) and dispatch signed HTTP POST payloads to `webhook-receiver/`?
3. What exact event names and payload schemas are passed to each hook at runtime?
4. How should webhook authenticity be validated (e.g., HMAC signature using `WEBHOOK_SECRET`)?
5. What retry, timeout, and dead-letter behavior is needed so billing actions are never blocked by webhook failures?

## Planned Verification Matrix

| Capability | Status | Notes |
| --- | --- | --- |
| Internal event hook system (`onBefore*` / `onAfter*` / `onEveryEvent`) | Documented - Runtime Verification Pending | Per official Event Hooks documentation |
| Module `Service.php` static hook listeners | Documented - Runtime Verification Pending | Prototype planned in `php-connector/` |
| Universal outbound HTTP webhook support | Pending Verification | Not confirmed; verify against installed version |
| Payload schema capture (sanitized) | Pending Verification | Capture during Phase 3 sandbox testing |
| HMAC signature validation | Pending Verification | Using placeholder `WEBHOOK_SECRET` in local POC |
| Retry / non-blocking dispatch | Pending Verification | Ensure billing flow is not slowed or broken |

## Execution Log

No webhook or event hook tests have been executed yet.
