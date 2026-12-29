# Support Ticket Integration

> **Verification Status:** Official Event Hooks docs note support/helpdesk hooks under a unified client/guest ticketing structure (**Documented - Runtime Verification Pending**). **Two-way ticket API operations remain Pending Verification.** Design outline only; no ticket sync logic has been implemented or tested.
>
> **References:**
> - `https://docs.fossbilling.org/extensions-and-development/event-hooks/`
> - `https://docs.fossbilling.org/extensions-and-development/api/`

## Objective

Validate a **two-way WhatsApp support ticket workflow** between authorized existing FOSSBilling installations and the existing **AI GreenTick** WhatsApp platform inside this isolated POC (no customer re-registration).

Customers are matched using **`tenant_id`**, **`client_id`**, **`email`**, **`verified_phone`**, and **`whatsapp_consent`**. Prefer allowlisted structured event hooks and REST APIs for production.

## Proposed Flow (To Be Validated)

### Outbound (FOSSBilling → WhatsApp)
1. Client opens a ticket or staff posts a reply in FOSSBilling.
2. Event hook / webhook triggers `webhook-receiver/`.
3. Receiver maps the ticket ID, client phone number, and message summary.
4. Receiver forwards a formatted payload to the AI GreenTick **mock/sandbox** endpoint.

### Inbound (WhatsApp → FOSSBilling)
1. Simulated inbound WhatsApp message arrives at `webhook-receiver/`.
2. Receiver identifies the linked FOSSBilling client and open ticket.
3. Receiver posts the reply via FOSSBilling API (or creates a new ticket if none is active).
4. Receiver logs correlation IDs to prevent duplicate messages/loops.

## Open Questions (Pending Verification)

| Question | Status |
| --- | --- |
| Which FOSSBilling API endpoints support creating/replying to tickets as client vs admin? | Pending Verification |
| How are ticket replies attributed so inbound loops are prevented? | Pending Verification |
| How should attachments or rich media be handled (if supported in POC)? | Pending Verification |
| How should multiple concurrent open tickets for one phone number be routed? | Pending Verification |
| What audit trail is required for synced messages? | Pending Verification |
