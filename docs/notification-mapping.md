# Notification Mapping

> **Verification Status:** All FOSSBilling events, payload fields, and WhatsApp template mappings below are **Pending Verification**. No events have been tested yet.

## Planned Business Notification Events

| # | Business Event | Candidate FOSSBilling Trigger | Key Payload Fields (Expected) | Target WhatsApp Use Case | Verification Status |
| --- | --- | --- | --- | --- | --- |
| 1 | Client registered | Client registration event hook | `client_id`, `email`, `first_name`, `phone` | Welcome message | Pending Verification |
| 2 | Invoice created | Invoice creation event hook | `invoice_id`, `client_id`, `total`, `currency`, `due_at` | New invoice alert | Pending Verification |
| 3 | Invoice payment reminder | Scheduled/due reminder hook | `invoice_id`, `client_id`, `total`, `due_at` | Payment due reminder | Pending Verification |
| 4 | Invoice paid | Invoice paid event hook | `invoice_id`, `client_id`, `total`, `paid_at` | Payment confirmation | Pending Verification |
| 5 | Invoice overdue | Overdue event hook | `invoice_id`, `client_id`, `total`, `due_at` | Overdue payment notice | Pending Verification |
| 6 | Service/order activated | Order activation event hook | `order_id`, `client_id`, `product_title` | Service activation notice | Pending Verification |
| 7 | Service/order suspended | Order suspension event hook | `order_id`, `client_id`, `reason` | Service suspension notice | Pending Verification |
| 8 | Upcoming Service Renewal Reminder | Candidate renewal/due hook or scheduled check (availability not assumed) | `order_id`, `invoice_id`, `client_id`, `product_title`, `due_at` | Renewal reminder alert | Pending Verification |
| 9 | Service Renewed | Candidate renewal/order event hook (availability not assumed) | `order_id`, `invoice_id`, `client_id`, `product_title`, `expires_at` | Renewal confirmation notice | Pending Verification |
| 10 | Support ticket opened | Ticket creation event hook | `ticket_id`, `client_id`, `subject`, `status` | Ticket acknowledgement | Pending Verification |
| 11 | Support ticket replied (staff) | Ticket reply event hook | `ticket_id`, `client_id`, `message`, `author` | Staff reply notification | Pending Verification |
| 12 | Support ticket closed | Ticket close event hook | `ticket_id`, `client_id`, `status` | Ticket closure notice | Pending Verification |

## Data Mapping Notes

- Phone number normalization (e.g., E.164 format using `AIGREENTICK_DEFAULT_COUNTRY_CODE`) is **Pending Verification**.
- Opt-in/consent handling for WhatsApp notifications is **Pending Verification**.
- Exact FOSSBilling event names, hook argument structures, and whether native renewal/reminder APIs or event hooks exist are **Pending Verification** (must be validated in Phase 3; do not assume availability).
