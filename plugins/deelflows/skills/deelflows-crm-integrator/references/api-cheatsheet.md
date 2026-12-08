# DeelFlows API cheatsheet

Base `https://app.deelflows.com/api/v1`, header
`Authorization: Bearer $DEELFLOWS_API_KEY`, JSON bodies. The full OpenAPI
document is at `/api/v1/openapi.json` (no key needed; the MCP resource
`deelflows://openapi/v1` has the same). Errors: `{ "error": "<code>", "message": "…" }`;
429 means slow down and retry after `Retry-After`.

## Inbound endpoints

| Method + path                                                                                                                                                               | Scope              | Use                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------------------------ |
| `POST /contacts`                                                                                                                                                            | contacts:write     | Upsert one Contact by phone          |
| `POST /contacts/bulk`                                                                                                                                                       | contacts:write     | Upsert up to 1,000; per-row results  |
| `GET /contacts/find?phone=`                                                                                                                                                 | contacts:read      | Look up by phone                     |
| `GET /contacts/{id}`                                                                                                                                                        | contacts:read      | One Contact                          |
| `PUT /contacts/{id}`                                                                                                                                                        | contacts:write     | Update properties of a known Contact |
| `POST /contacts/import`                                                                                                                                                     | contacts:write     | Async CSV import job                 |
| `GET /contacts/import/{jobId}`                                                                                                                                              | contacts:read      | Job status                           |
| `GET /contacts/import/{jobId}/errors.csv`                                                                                                                                   | contacts:read      | Failed rows with reasons             |
| `POST /events`                                                                                                                                                              | events:write       | Record a custom event                |
| `GET/POST /user-properties`                                                                                                                                                 | user_properties:\* | Read or create properties            |
| `GET/POST /deals`, `GET/PATCH/DELETE /deals/{id}`                                                                                                                           | deals:\*           | Deals (REST can set Won with value)  |
| `GET/PUT /pipeline-stages`                                                                                                                                                  | deals:\*           | Stage list                           |
| `GET /segments`                                                                                                                                                             | segments:read      | Segments and sizes                   |
| `POST /catalogs/{catalogId}/products/import`                                                                                                                                | catalogs:write     | Bulk products                        |
| `GET/POST /webhooks`, `/webhooks/{id}`, `/webhooks/{id}/test`, `/webhooks/{id}/rotate-secret`, `/webhooks/{id}/deliveries`, `/webhooks/{id}/deliveries/{deliveryId}/replay` | webhooks:\*        | Manage webhooks                      |

### Upsert a Contact (with consent from the source)

```http
POST /api/v1/contacts
{
  "phone": "+35799123456",
  "properties": {
    "firstName": "Lena",
    "budgetMax": 450000,
    "budgetCurrency": "EUR",
    "preferredLocations": ["Limassol", "Paphos"],
    "leadSource": "Webinar",
    "crmId": "hs-48213",
    "subscribed": true
  }
}
```

`subscribed: true` (inside `properties`) records an API opt-in. Send it only
when the person gave WhatsApp consent in your form. Without it the Contact
stays as it was (new Contacts: Not opted in).

### Bulk upsert

```http
POST /api/v1/contacts/bulk
{
  "contacts": [
    { "phone": "+971501234567", "properties": { "firstName": "Omar", "subscribed": true } },
    { "phone": "+905321234567", "properties": { "firstName": "Elif" } }
  ],
  "consentSource": "Website enquiry form, WhatsApp checkbox"
}
```

Each row returns `created`, `updated` or `failed` with an error. Safe to
retry: upserts by phone.

### Record an event

```http
POST /api/v1/events
{ "phone": "+35799123456", "event": "ConsultationBooked", "properties": { "startsAt": "2026-12-14T10:00:00Z", "agent": "Maria" } }
```

Give `phone` or `contactId` of a Contact that **already exists**: an
unknown Contact gets 404, so upsert the Contact first (`POST /contacts`).
Answers 202. Define the event with `event_define` beforehand so Segments and
Journeys can offer it and its property types before it first fires. Not
de-duplicated: send from an outbox once.

### Create or move a Deal

```http
POST /api/v1/deals
{ "contactId": "<id>", "title": "Marina A-1203", "stage": "Reservation", "productId": "<uuid>", "notes": "Reservation fee paid" }

PATCH /api/v1/deals/{id}
{ "stage": "Won", "value": 465000, "currency": "EUR" }
```

Moving into `Won` over REST records a sale (feeds reporting and Meta
conversion events); moving out takes it back. Do it only from the CRM's own
"closed won" signal.

## Outbound webhooks

Events: `message.received`, `message.status`, `flow.submitted`,
`contact.created`, `contact.updated`, `contact.opted_in`,
`contact.opted_out`, `deal.created`, `deal.stage_changed`, `deal.won`,
`conversation.ai_scored`, `conversation.escalated`,
`conversation.assigned`, `journey.completed`, `template.status_updated`.

Body:

```json
{
  "id": "6c1e…",
  "event": "contact.opted_out",
  "workspaceId": "…",
  "timestamp": "2026-12-08T10:15:02.114Z",
  "data": { "…": "event specific" }
}
```

Headers: `Content-Type: application/json`, `User-Agent`,
`X-DeelFlows-Event`, `X-DeelFlows-Delivery` (same across retries of one
delivery), `X-DeelFlows-Timestamp` (unix seconds), `X-DeelFlows-Signature:
v1=<hex HMAC-SHA256(secret, "<timestamp>.<raw body>")>`.

A **replay** is a new delivery with a new id, so de-duplicate on a business
key too (`event` + contact id + the field that changed, or the message id).

MCP: `webhook_create { "url", "events" }`, `webhook_update { "webhook_id",
"url"?, "events"?, "enabled"? }`, `webhook_test { "webhook_id", "event"? }`
(sends a sample with `test: true`), `webhook_deliveries`, `webhook_replay`,
`webhook_rotate_secret`, `webhook_delete`.

## Mapping templates

### Real-estate CRM (pre-sale and resale)

| CRM                                                          | DeelFlows                                     | Direction |
| ------------------------------------------------------------ | --------------------------------------------- | --------- |
| Lead / Contact phone                                         | phone                                         | →         |
| Lead id                                                      | `crmId`                                       | →         |
| Buyer type, budget, currency, locations, timeline, financing | user properties                               | →         |
| WhatsApp consent checkbox                                    | `subscribed: true` + `consentSource`          | →         |
| Webinar registered / attended                                | events `WebinarRegistered`, `WebinarAttended` | →         |
| Meeting booked / held                                        | `ConsultationBooked`, `ConsultationAttended`  | →         |
| Deal stage                                                   | Deal stage (`PATCH /deals/{id}`)              | →         |
| Opt-out                                                      | `contact.opted_out`                           | ←         |
| Qualified by AI                                              | `conversation.ai_scored` (score, temperature) | ←         |
| Needs a human                                                | `conversation.escalated`                      | ←         |
| New WhatsApp lead                                            | `contact.created`                             | ←         |

### Clinic

Booking system → `appointmentAt` (datetime) + `AppointmentBooked`;
completed → `AppointmentCompleted`; DeelFlows → `flow.submitted` (intake
form) and `contact.opted_out` back.

### Ecommerce without a native integration

Order created → event `OrderPlaced` (properties `orderId`, `total`,
`currency`) + `ordersCount` / `totalSpent` / `lastOrderAt`. Shopify,
WooCommerce and Salla stores should use the built-in connectors instead.

## Sync rules of thumb

- Upsert by phone; never delete in DeelFlows because a CRM record was
  deleted, only stop syncing (or record an opt-out if the person asked).
- Backfill once with `/contacts/bulk` in chunks of 1,000, then go
  incremental from CRM webhooks or a modified-since poll.
- Respect 429s: queue and retry with backoff.
- Log the DeelFlows contact id in the CRM.
