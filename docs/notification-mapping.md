# Notification Mapping

> **Verification Status:** Official Event Hooks and Email Templates documentation reviewed on `2026-12-26`. Documented hook/template references are marked **Documented - Runtime Verification Pending**. Unconfirmed triggers, payload fields, and WhatsApp template mappings remain **Pending Verification**. No events have been tested yet.
>
> **References:**
> - `https://docs.fossbilling.org/extensions-and-development/event-hooks/`
> - `https://docs.fossbilling.org/admin-guide/email-templates/`

## Official Notification Templates Notes (Twig Sandbox)

- Email templates run inside a **Twig sandbox** (supports tags/filters such as `if`, `format_date`, `markdown_to_html`). — **Documented - Runtime Verification Pending**
- Dynamic variables are passed by the triggering module and shown in the admin panel's **Variables** tab (populated for Live Preview once the action is triggered). — **Documented - Runtime Verification Pending**
- Common recurring variables documented: `staff_member_name`, `c.first_name`, `guest.system_company.name`, `guest.system_email.signature`. — **Documented - Runtime Verification Pending**
- Built-in templates can be restored via **Bulk Actions → Regenerate Built-in Templates** (overwrites customizations). — **Documented - Runtime Verification Pending**

## Planned Business Notification Events

| # | Business Event | Candidate FOSSBilling Trigger | Key Payload Fields (Expected) | Target WhatsApp Use Case | Verification Status |
| --- | --- | --- | --- | --- | --- |
| 1 | Client registered | `onAfterAdminClientCreate` / `onAfterAdminCreateClient` (client-side signup hook to confirm) | `client_id`, `email`, `first_name`, `phone` | Welcome message | Documented - Runtime Verification Pending |
| 2 | Invoice created | Invoice creation/approval hook (e.g., `onAfterAdminInvoiceApprove` documented) | `invoice_id`, `client_id`, `total`, `currency`, `due_at` | New invoice alert | Documented - Runtime Verification Pending |
| 3 | Invoice payment reminder | Scheduled/due reminder hook or template trigger (availability not assumed) | `invoice_id`, `client_id`, `total`, `due_at` | Payment due reminder | Pending Verification |
| 4 | Invoice paid | Invoice paid/transaction event hook | `invoice_id`, `client_id`, `total`, `paid_at` | Payment confirmation | Pending Verification |
| 5 | Invoice overdue | Overdue event hook | `invoice_id`, `client_id`, `total`, `due_at` | Overdue payment notice | Pending Verification |
| 6 | Service/order activated | `onAfterAdminOrderActivate` | `order_id`, `client_id`, `product_title` | Service activation notice | Documented - Runtime Verification Pending |
| 7 | Service/order suspended | `onAfterAdminOrderSuspend` (batch: `onAfterAdminBatchSuspendOrders`) | `order_id`, `client_id`, `reason` | Service suspension notice | Documented - Runtime Verification Pending |
| 8 | Upcoming Service Renewal Reminder | Candidate renewal/due hook or scheduled check (availability not assumed) | `order_id`, `invoice_id`, `client_id`, `product_title`, `due_at` | Renewal reminder alert | Pending Verification |
| 9 | Service Renewed | `onAfterAdminOrderRenew` | `order_id`, `invoice_id`, `client_id`, `product_title`, `expires_at` | Renewal confirmation notice | Documented - Runtime Verification Pending |
| 10 | Support ticket opened | Support/helpdesk ticket creation hook (exact name to confirm) | `ticket_id`, `client_id`, `subject`, `status` | Ticket acknowledgement | Pending Verification |
| 11 | Support ticket replied (staff) | Support/helpdesk ticket reply hook (exact name to confirm) | `ticket_id`, `client_id`, `message`, `author` | Staff reply notification | Pending Verification |
| 12 | Support ticket closed | Support/helpdesk ticket close hook (exact name to confirm) | `ticket_id`, `client_id`, `status` | Ticket closure notice | Pending Verification |

## Notification Routing & Safety Rules

- **POC testing priority:** Test **BCC capture** and **sent-email logging** using local **Mailpit** and synthetic data only, and inspect **email APIs** and **template parameters**.
- **Production preference:** Prefer **allowlisted structured event hooks and REST APIs** over raw email scraping/forwarding.
- **Explicit exclusions (NEVER forward):** **Authentication** emails (e.g., login alerts/OTPs) and **password-reset** emails must not be forwarded to WhatsApp.
- **Recipient gating:** Deliver only when mapped by `tenant_id`, `client_id`, `email`, `verified_phone`, and `whatsapp_consent`.

## Data Mapping Notes

- Previously verified in sandbox UI (not yet API-tested): client creation, welcome email, product creation, and addon creation. Saved pricing remains **Pending Verification**.
- Phone number normalization (e.g., E.164 format using `AIGREENTICK_DEFAULT_COUNTRY_CODE`) is **Pending Verification**.
- Opt-in/consent handling (`whatsapp_consent`) for WhatsApp notifications is **Pending Verification**.
- Exact FOSSBilling event names, hook argument structures, email template variable sets, and whether native renewal/reminder APIs or event hooks exist must be verified at runtime in Phase 3.
