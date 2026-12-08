# Campaign recipes

Each recipe is a build sheet in dependency order. Adapt names, markets and
languages to the Workspace; reuse anything `segment_list`, `template_list`,
`flow_list` and `journey_list` already have. Journey specs live in the
journey architect's `journey-blueprints.md` (ids in brackets).

## Contents

- [Real estate: pre-sale webinar](#real-estate-pre-sale-webinar)
- [Real estate: lead follow-up from a CRM or lead ads](#real-estate-lead-follow-up-from-a-crm-or-lead-ads)
- [Ecommerce: seasonal offer to past buyers](#ecommerce-seasonal-offer-to-past-buyers)
- [Ecommerce: cart recovery and post-purchase](#ecommerce-cart-recovery-and-post-purchase)
- [Clinic: appointment reminders and recall](#clinic-appointment-reminders-and-recall)
- [Restaurant: feedback and comeback](#restaurant-feedback-and-comeback)
- [Language notes](#language-notes)

## Real estate: pre-sale webinar

Goal: registrants attend and book a consult within 7 days.

1. `event_define` `WebinarRegistered` {webinar_id, webinar_title, start_at (date), start_local, join_url, replay_url} and `WebinarAttended` {webinar_id}; the webinar tool posts them (give the user `how_to_send`).
2. `event_define` `ConsultBooked` {start_at (date), start_local, meeting_url} for the booking tool.
3. Segments: "Opted in" (`subscribed` = true); invite audience = opted in, tag `lead`, not tag `webinar-registered`.
4. Templates (en + ar, one `template_group_key` per message): UTILITY confirm, reminder 4 d, 1 d (quick replies "I'll be there" / "Send me the replay"), 1 h with link, live now, replay + "Book a 1:1"; MARKETING invite with IMAGE header; MARKETING follow-up offer.
5. Invite: `broadcast_prepare` with `header_media` (project render) to the invite Segment, `broadcast_send` after yes.
6. Journey [webinar_countdown] on `WebinarRegistered`; consults go through [consult_call_reminders] on `ConsultBooked`.
7. AI Agent answers registrants' questions inside the service window and books consults.
8. KPIs: show rate, consults booked per attendee, opt-outs per marketing send.

## Real estate: lead follow-up from a CRM or lead ads

Goal: a consult booked within 14 days of the lead.

1. Trigger: `MetaLeadCreated` for Meta lead ads, or a custom `LeadCreated` from the CRM (`event_define` with source, project, budget).
2. Pipeline: `pipeline_stages_get`; keep New, Contacted, Viewing, Proposal, Won, Lost unless the agency has its own.
3. Flow (optional): buyer profile (budget band, timeline, purpose, OptIn bound to `subscribed`), see `whatsapp-flows.md`.
4. Templates: UTILITY lead acknowledgement ("thanks for your enquiry about ..."); MARKETING nudge with DOCUMENT header (brochure / payment plan).
5. Journey [real_estate_inbound_lead]: ack, `assign_agent` + `deal_upsert` Contacted at once, wait, Opt-in guard, nudge; silent leads go to [real_estate_long_nurture].
6. CRM sync: `webhook_call` in the Journey, or a Workspace webhook on Deal changes (`deelflows-crm-integrator`).
7. KPIs: first response time, reply rate, consults booked, cost per consult.

## Ecommerce: seasonal offer to past buyers

Goal: orders from past buyers in the offer window (Ramadan, Black Friday, back to school).

1. Segment: opted in AND ordered in the last 365 days AND not ordered in the last 14 days (`deelflows-segments-audiences`).
2. Template: MARKETING, IMAGE header, one offer, one proof point, one link, quick replies including Stop; en + ar + tr variants as the market needs.
3. Send: `broadcast_prepare` with `header_media`, review audience, Opt-in split and cost, `broadcast_send` after yes. For a later time, the Operator schedules the Draft in the dashboard.
4. Follow-up for non-buyers: a Segment-triggered Journey on the same audience with `split_event` on the order event after 2 days and one last reminder in `if_false`.
5. Replies: the AI Agent answers size, stock, shipping and payment questions.

## Ecommerce: cart recovery and post-purchase

1. Events: `ShopifyCheckoutStarted` / `ShopifyOrderCreated` (or the WooCommerce / Salla equivalents) arrive from the store connection.
2. Templates: two MARKETING cart reminders (product IMAGE header), UTILITY order confirmation, UTILITY review request, MARKETING replenishment.
3. Journeys [ecommerce_abandoned_checkout] and [ecommerce_post_purchase]. A third cart touch with an incentive is a separate Journey so the main one stays at two touches.
4. KPIs: recovery rate, revenue per recipient, opt-outs.

## Clinic: appointment reminders and recall

1. `event_define` `AppointmentBooked` {start_at (date), start_local, service, clinic_address, map_url}; the booking system posts it on each booking and reschedule.
2. Templates: UTILITY confirmation, 48 h reminder with Confirm / Reschedule quick replies, 2 h reminder with the map; MARKETING recall (only to opted-in patients).
3. Journey [clinic_appointment]. Replies go to the front desk in the Inbox or to an AI Agent with booking rules.
4. Keep diagnoses and treatment details out of template text.

## Restaurant: feedback and comeback

1. Event: a visit or order event from the POS or booking tool (`event_define` `VisitCompleted` {branch, party_size}).
2. Templates: UTILITY thank-you with a feedback quick reply; MARKETING comeback offer with an IMAGE header.
3. Journey [restaurant_visit_feedback]: feedback 2 h after the visit at a sensible local hour, comeback offer after 14 days behind the Opt-in guard and a "visited again?" split.
4. Birthdays: a date user property and `wait_relative_date` with `source: "user_property"`.

## Language notes

- One template per language, linked by `template_group_key`; the Subscriber's `language` user property picks the variant at send time. Set it from the CSV, a Flow answer or `set_user_property`.
- **Arabic (ar)**: natural MSA that Gulf and Levant readers both accept; keep numbers, prices and links left to right; avoid Friday midday sends.
- **Turkish (tr)**: formal "siz" for first contact; write for the Turkish market rather than translating English copy.
- **English (en)**: international buyers; name the city with every time ("18:00 Dubai time").
- Legal, price and residency facts are checked per language and country, never machine-translated.
