# Pipeline playbook

## How DeelFlows pipelines work

- One ordered stage list per Workspace (`pipeline_stages_get`).
- A Deal belongs to one Contact, sits in one stage, and may link one
  product (`product_id` from `product_list`).
- Only the stage named `Won` (any case) counts as the sale. Marking a Deal
  Won (and its value and currency) is done by the Operator in the dashboard;
  `deal_move_stage` refuses moves into or out of Won.
- `pipeline_stages_set` replaces the whole list. It cannot rename, and it
  refuses to drop a stage that still holds Deals.
- Creating or moving a Deal records `Deal created` / `Deal stage changed`
  events; a Running Journey listening to them makes the write refuse with
  `WouldReachSubscribers`.
- No owner or close date on Deals over these tools: use `leadOwner` (user
  property) and notes.

## Stage sets

Each stage needs an exit criterion (what must be true to move on) and an
expected dwell time (to flag stuck Deals).

### Real estate: pre-sale / off-plan (international)

| Stage                  | Exit criterion                                           | Dwell   |
| ---------------------- | -------------------------------------------------------- | ------- |
| New enquiry            | Replied, buyer type and budget known                     | 2 days  |
| Qualified              | Budget fits, timeline ≤ 12 months, decision maker known  | 7 days  |
| Webinar / presentation | Attended the webinar or a project video call             | 14 days |
| Consultation booked    | Call on the calendar (`consultationAt` set)              | 7 days  |
| Viewing / site visit   | Visited in person or a live video tour                   | 21 days |
| Reservation            | Reservation fee paid, unit held                          | 14 days |
| Won                    | SPA signed and deposit received (Operator marks it)      |         |
| Lost                   | Reason in notes: budget, timing, competitor, unreachable |         |

```json
{
  "stages": [
    { "name": "New enquiry" },
    { "name": "Qualified" },
    { "name": "Webinar" },
    { "name": "Consultation booked" },
    { "name": "Viewing" },
    { "name": "Reservation" },
    { "name": "Won" },
    { "name": "Lost" }
  ]
}
```

### Real estate: resale and rentals (local agency)

New lead → Contacted → Viewing scheduled → Viewed → Offer / Application →
Won → Lost. Dwell: 1 / 3 / 7 / 7 / 14 days.

### Clinic

New enquiry → Consultation booked → Consultation attended → Treatment plan
sent → Won (treatment booked and paid) → Lost.

### Restaurant (events, catering, group bookings)

Enquiry → Menu sent → Tasting / call → Deposit requested → Won → Lost.

### Ecommerce (B2B, wholesale, high-ticket items)

Lead → Quote sent → Negotiation → Won → Lost. Retail orders don't belong on
a board: use order events and Segments.

## Events to define for a CRM-driven funnel

`event_define` input:

```json
{
  "name": "ConsultationBooked",
  "label": "Consultation booked",
  "description": "Sent by the booking tool when a buyer books a call.",
  "properties": [
    { "name": "startsAt", "label": "Starts at", "type": "date" },
    { "name": "agent", "label": "Agent", "type": "string" },
    { "name": "channel", "label": "Channel", "type": "string" }
  ]
}
```

Property types: `string`, `number`, `boolean`, `date`. Names starting with
Shopify, WooCommerce, Salla, Meta or DF are reserved. The result includes
`how_to_send` (REST path and body example).

Suggested set: `WebinarRegistered`, `WebinarAttended` (property `webinar`),
`ConsultationBooked`, `ConsultationAttended`, `ViewingCompleted`,
`ReservationPaid` (properties `project`, `unit`, `amount`, `currency`),
`VisitCompleted` (restaurants), `AppointmentCompleted` (clinics).

Record a one-off event by hand with `event_track`:

```json
{
  "event": "ConsultationAttended",
  "phone": "+35799123456",
  "properties": { "agent": "Maria" },
  "idempotency_key": "consult-2026-12-14-35799123456"
}
```

Give the same `idempotency_key` on a retry and it won't be recorded twice.

## Deal tool arguments

```json
// deal_create
{ "subscriber_id": "<from subscriber_search>", "stage": "Qualified", "product_id": "<from product_list>", "title": "Marina Residences · 2BR", "notes": "Budget 450k EUR, cash, wants sea view" }

// deal_update
{ "deal_id": "<uuid>", "notes": "Second call 12 Dec; sent payment plan PDF", "product_id": null }

// deal_move_stage
{ "deal_id": "<uuid>", "stage": "Consultation booked" }

// deal_list (one page per stage for a board review)
{ "stage": "Reservation", "limit": 50 }
```

## Board review recipe

1. `pipeline_stages_get`, then `deal_list { "stage": "<each stage>", "limit": 50 }`,
   following `next_cursor`.
2. For each stage, count Deals and list those with `updated_at` older than
   the dwell time.
3. Report: totals per stage, stuck Deals (Contact name, title, days idle),
   conversion between neighbouring stages if history is visible, and one
   next action per stuck Deal (send consultation slots, share brochure,
   ask the agent).
4. Offer a Segment of stuck Contacts (tag them with `subscriber_upsert`
   `add_tags: ["stuck-proposal"]` after a yes) and a nudge Journey.

## Lead scoring

Keep `leadScore` (number) and `leadTemperature` (select) on the Contact; the
weights live in `deelflows-segments-audiences/references/segment-recipes.md`.
Hot leads get a human reply within minutes: response speed is the biggest
single driver of booked consultations.
