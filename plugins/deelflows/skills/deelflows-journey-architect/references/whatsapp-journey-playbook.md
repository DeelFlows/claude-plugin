# WhatsApp Journey playbook

Distilled from Meta's documentation and from how Klaviyo, Braze and
Customer.io model flows (research, Dec 2026). Vendor numbers are directional:
never show them to a user as a promise.

## Contents

- [Ten rules for every Journey](#ten-rules-for-every-journey)
- [Consent and Opt-in](#consent-and-opt-in)
- [Which message type each step needs](#which-message-type-each-step-needs)
- [Template category: utility or marketing](#template-category-utility-or-marketing)
- [Timing and cadence defaults](#timing-and-cadence-defaults)
- [Vertical notes](#vertical-notes)
- [Languages: en, ar, tr and more](#languages-en-ar-tr-and-more)
- [KPIs to propose](#kpis-to-propose)
- [Anti-patterns to refuse or flag](#anti-patterns-to-refuse-or-flag)

## Ten rules for every Journey

1. **Start from one goal** (booked, attended, purchased, replied) and a window (e.g. 14 days). Every step must move toward it.
2. **Stop messaging converters.** No native exit conditions: put a `split_event` (purchase/booking event) or `split_segment` (customers) before each marketing nudge.
3. **Earn replies.** Quick-reply buttons on every outbound template. A reply opens the 24 h service window: follow-ups inside it are free-form Inbox / AI Agent messages, and marketing templates sent inside it do not count toward Meta's per-user marketing limit.
4. **Click-to-WhatsApp ad leads wrote first.** Answer within 24 h and a free entry-point window opens (up to 7 days per Meta's current docs) in which all message types are free: do the qualification there, with the AI Agent, not with templates.
5. **Every wait that expects an answer needs a silence path** (`if_false` of the reply split) that does something useful: a nudge, a slower track, or a tag.
6. **Quiet hours.** `wait_local_time` (e.g. 10:00, Mon-Thu) before marketing sends. Reminders tied to a time (1 h before a call) are exempt.
7. **Caps.** At most 1 marketing template per Subscriber per day and 2-4 per week across all Journeys and Broadcasts. Sunset Subscribers who ignored 3-5 marketing templates in a row (tag `dormant`).
8. **Hand off at high intent.** A reply, "Call me", a price or availability question, or a qualifying budget: `assign_agent` to an AI Agent and move the Deal (`deal_upsert`); notify the CRM (`webhook_call`). Automation books; people close.
9. **Consent first.** Every MARKETING send needs Opt-in (see below). No marketing templates to US (+1) numbers (Meta does not deliver them). On Meta error 131049 (per-user marketing limit) never retry in a loop.
10. **Measure the goal, not opens**: conversion in the window, cost per conversion, opt-out rate.

## Consent and Opt-in

- Journeys do **not** check consent when they send. The design must.
- Make one Segment "Opted in" (`subscribed` = true) and reuse it. Guard each
  MARKETING send with it: a Segment trigger that requires it, or a
  `split_segment` on it with the send in `if_true`. `journey_save_draft`
  flags an unguarded one as `MarketingSendWithoutOptIn`, and
  `journey_publish` repeats it in `warnings` with the `not_opted_in` count.
- UTILITY messages about the Subscriber's own booking, order or registration
  do not need the guard.
- Collect consent where it is given: a WhatsApp Flow `OptIn` bound to
  `subscribed`, a lead form, checkout, or a CSV with a consent column. Never
  set `subscribed` from an assistant or a Journey.
- Every marketing template carries a "Stop" quick reply; handle it in the
  Inbox or AI Agent.

## Which message type each step needs

| Situation                                                                  | Cheapest correct choice                                                                                                    |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Subscriber replied < 24 h ago                                              | Free-form reply from the Inbox or AI Agent (service message; 1,000 free per number per month, then charged since Oct 2026) |
| Entered via Click-to-WhatsApp ad, business replied < 24 h                  | Everything is free inside the entry-point window (up to 7 days)                                                            |
| No open window, factual message about their own booking/order/registration | UTILITY template                                                                                                           |
| No open window, persuasive (offer, invitation, nudge, re-engagement)       | MARKETING template                                                                                                         |

Journeys always send templates. Pricing is per delivered message, by category
and the recipient's country; Saudi Arabia and UAE marketing rates rose on
1 Oct 2026, and Western Europe is far pricier than the Gulf. Never quote
rates from memory: show an estimate from the Workspace (`broadcast_prepare`
returns real rates for Broadcasts) and name the markets.

## Template category: utility or marketing

- Meta classifies by **content**. A utility submission that persuades is approved as MARKETING (and billed as such). Approved templates can be re-reviewed.
- UTILITY must be non-promotional and tied to something the Subscriber did: booking, registration, order, account.
- Webinar and consult reminders to **registrants** are utility-eligible when factual: title, time in their time zone, join link, "reply to reschedule". Add "Don't miss our exclusive offer" and it becomes marketing. Invitations to people who did not register are marketing.
- When a reminder is needed, draft the strict-utility body and use it by default.
- Every marketing template: one value proposition, one proof point, one call to action, and a "Stop" quick reply (opt-outs do not hurt quality; blocks and reports do).

## Timing and cadence defaults

| Flow                       | Cadence                                                                                                                                          |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Inbound lead               | Reply within 1-2 min; silence -> nudge next business morning; silence 48 h -> second nudge (media); then slow nurture                            |
| Consult / appointment      | Confirm at once; reminder T-24 h (ask to confirm) or T-48 h for clinics; T-1 h / T-2 h with link or map; T+2 h attended split; no-show -> rebook |
| Webinar                    | Confirm; T-4 d (what you will learn, invite questions); T-1 d; T-1 h; T-0 live now; T+3 h replay to no-shows, consult CTA to attendees           |
| Long nurture (real estate) | Every 2-4 weeks, max 2 marketing templates a month, Tue-Thu 10:00 local, value only (progress photos, price list updates, payment-plan PDF)      |
| Abandoned checkout         | 30-60 min, 23 h, 48-72 h; incentive only on the last touch; max 3                                                                                |
| Browse abandonment         | One message about 1 h later, max 1 per 7 days                                                                                                    |
| Post-purchase              | Confirm (utility); review ask 3-7 days after delivery; replenishment at the product's cycle                                                      |
| Win-back                   | 2-4 touches over 10-14 days, 3-5 days apart, then sunset                                                                                         |

Use `wait_relative_date` with `if_past: "skip"` for every "before the event"
reminder so late registrants do not get stale messages, and `"send_now"` for
"after the event" steps.

## Vertical notes

**Real estate (pre-sale / off-plan; e.g. Cyprus, Athens, Berlin; Gulf and
international investors).** Leads arrive from Meta lead ads, portals, the
website and Click-to-WhatsApp ads (about 100 a month is typical for a boutique
agency: every lead matters, so speed and follow-up beat volume). Qualify on
budget band, timeline, purpose (live, rent out, resale, residency) and
financing, ideally with a WhatsApp Flow whose answers bind to user properties.
State facts, not hype: price from, payment plan %, handover date; yield
estimates with a disclaimer; residency / Golden Visa claims only when legally
accurate for that country and price. Brochures and payment plans travel well
as DOCUMENT headers, progress updates as IMAGE or VIDEO headers. Many Gulf
investors prefer a call or voice note: offer "Call me" and hand off. Webinars
feed consult calls; consult calls feed reservations (Deal stages).

**Ecommerce.** Use the store's events (Shopify, WooCommerce, Salla). Never
discount on touch 1. The AI Agent answers shipping, size and payment
questions inside the service window.

**Clinics and service businesses.** Reminders with Confirm / Reschedule;
keep health details out of template text unless the patient agreed; recall at
the treatment interval.

**Restaurants.** Feedback 2 h after the visit at a sensible local hour;
comeback offer after 2 weeks of no visit; birthdays from a date user property.

**Agencies running this for clients.** One Workspace per client brand; never
mix audiences.

## Languages: en, ar, tr and more

- One template per language, linked by the same `template_group_key`. A `send_template` step names one variant; at send time the Subscriber's `language` user property picks the matching variant of the group. Make sure `language` is set (CSV import, Form answer or `set_user_property`).
- Arabic: write natural Gulf-friendly MSA, not literal translation; keep numbers and links left-to-right inside RTL text; avoid Friday midday sends.
- Turkish: formal "siz" for first contact; Turkish market copy is its own, not a translation of the English one.
- Prices, legal and residency facts must be checked per language, never machine-translated.
- Show times in the Subscriber's own time zone and name the city for investors abroad ("18:00 Dubai time").

## KPIs to propose

| Journey            | Goal (window)             | Leading signals                                 | Guardrail                      |
| ------------------ | ------------------------- | ----------------------------------------------- | ------------------------------ |
| Inbound lead       | Consult booked (14 d)     | First response < 5 min, reply rate, qualified % | Opt-out < 2 % per touch        |
| Consult reminders  | Attended                  | Confirmations at T-24 h, show rate              | -                              |
| Webinar            | Attended -> consult (7 d) | Show rate, T-4 d reply rate, replay views       | Utility-only reminders         |
| Long nurture       | Re-engaged (90 d)         | Reply rate per touch                            | <= 2 marketing / month, sunset |
| Abandoned checkout | Order (3-7 d)             | Recovery rate, revenue per recipient            | <= 3 touches                   |
| Welcome            | First conversion (7 d)    | Welcome reply rate                              | 30-day opt-out                 |

Read results with `journey_list` and the `journey_id` a week after launch.
`stats` gives entered and completed counts; `step_stats` gives each step's
`delivered_pct`, `read_pct` (read rate), `replied_pct` (reply rate) and, for
branches, `if_false_pct` / `joined_pct`. Look for:

- Low `delivered_pct`: wrong numbers, Meta per-user marketing limit (131049) or a media problem. Check templates and audience before changing copy.
- High `read_pct` but low `replied_pct`: weak call to action or no quick replies.
- A guard split whose `if_false_pct` is near 100 % long after launch: the conversion event is not arriving; check the business's system with `event_list`.

Suggest one change at a time and compare a week later.

## Anti-patterns to refuse or flag

- Daily marketing to the same Subscriber; fake deadlines; a discount on the first cart touch.
- Utility templates with promotional words (they get reclassified and the cost plan breaks).
- A wait for a reply with no silence path; a Journey with no goal or guard split.
- "4 days to go" sent to someone who registered an hour ago (missing `if_past: "skip"`).
- Treating no-shows or non-responders as dead: rebook no-shows, move silent leads to slow nurture.
- Marketing sends with no Opt-in guard; re-entering the same Subscriber without need (`can_run_multiple` true on a welcome series).
- A media-header template with no `header_media` link (Meta refuses every send; the save says `MissingHeaderMedia`).
- Several Journeys plus Broadcasts hitting the same Subscriber on one day: check `sends_per_subscriber` and the other live Journeys before adding a new one.
