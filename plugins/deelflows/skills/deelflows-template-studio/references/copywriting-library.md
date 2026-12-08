# Copywriting library

Patterns that pass review and get tapped. Merge tag names below are
**examples**: confirm each exists with `workspace_get` (user properties) or
`event_list` (event properties) before using it. Otherwise write the detail as
fixed text, or ask the Operator to create the property with
`user_property_create`.

## Contents

1. Format decision table
2. Reusable media templates (one template, many projects)
3. The 5-line skeleton
4. Button strategy
5. Real estate: pre-sale projects, webinars, consultations, viewings
6. Ecommerce
7. Clinics, restaurants, agencies
8. Self-critique rubric

## 1. Format decision table

| The need                                                 | Format                                                            | Category                               |
| -------------------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------- |
| Confirm or remind about a booking, call, order           | Text (+ `header_text` with the date) + 1–2 quick replies or a URL | UTILITY                                |
| Share a document (brochure, price list, invoice, ticket) | DOCUMENT header                                                   | UTILITY when requested, else MARKETING |
| Announce one thing (launch, new menu, event)             | IMAGE or VIDEO header + URL + quick replies                       | MARKETING                              |
| Let them compare 2–10 items                              | Carousel (`carousel.product_ids` or `cards`)                      | MARKETING                              |
| Spotlight one Catalog Product                            | `single_product_id`                                               | MARKETING                              |
| Give a discount code                                     | COPY_CODE (`code`), code also in the body                         | MARKETING                              |
| Collect answers (budget, unit type, slot)                | FLOW button                                                       | either                                 |
| Get them on a call with a person                         | `whatsapp_call_button: true`, or PHONE_NUMBER                     | either                                 |
| Re-open a cold conversation                              | Text + 2–3 quick replies ("permission ask")                       | MARKETING                              |

Prefer quick replies when the next step is a conversation: a tap opens the
24-hour window, so the Inbox, the AI Agent or a Journey branch can continue.

## 2. Reusable media templates (one template, many projects)

The media in a template is the **sample** Meta reviews. Every send can carry a
different file of the same format:

- Journey: `send_template` step with `"header_media": {"format": "DOCUMENT", "media_url": "https://agency.example/brochures/spree-lofts.pdf"}` (required on the step for a media template).
- Broadcast: `broadcast_prepare` with `header_media`.

So for an agency with projects in Cyprus, Berlin and Athens, build **one**
`project_brochure` DOCUMENT template and **one** `project_launch` IMAGE
template, each with a `{{projectName}}` tag, and pass the project's file and
name per send. One template per project uses up the 5 daily submissions,
multiplies by languages, and leaves the Operator with dozens of near-duplicates
that Meta may reject as duplicates anyway. Make a dedicated template only when
the copy itself differs (a different offer or audience).

## 3. The 5-line skeleton

WhatsApp hides everything after about 5 lines behind "Read more", so the first
line carries the message.

```
Line 1  Hook: Hi {{firstName}} + the one fact that matters, key fact in *bold*
Line 2  Value: what they get, or why now (one sentence)
Line 3  Proof or detail: price from, date, one spec, one social proof
Line 4  Urgency or ease: a real deadline, or "takes 30 seconds"
Line 5  Micro-CTA: which button to tap
Footer  "Reply STOP to opt out" (MARKETING)
Buttons 1 primary CTA + 1 soft quick reply (+ "Stop")
```

- Length: MARKETING 160–450 characters, UTILITY 80–300. Utility = facts first: who, what, when, where, reference.
- Emoji: 0–1 in UTILITY, 1–3 in MARKETING, as line markers (📍 📅 🕒 🏠 ✅). Never in the header.
- Merge tags: 2–4, never whole sentences in a tag, at least 3 fixed words per tag. Open with "Hi {{firstName}}," not the tag alone.
- Persuasion that passes review: a real date ("Pre-launch prices end Fri 13 Dec"), true scarcity ("12 of 40 units left in Phase 1"), relevance ("Because you asked about 2-bed units in Limassol"), verifiable proof ("300+ investors joined the last session"). Fake countdowns, "LAST CHANCE!!!" and guaranteed returns do not pass.
- Frameworks: Hook → Value → Proof → CTA for marketing; "4W + ref" (what, when, where, what next + reference) for utility; a two-button "permission ask" for re-engagement.

## 4. Button strategy

- **QUICK_REPLY** gets the most engagement and opens the 24-hour window. Verb-first, ≤ 20 characters: "Book a call", "Send prices", "Not now". A Journey can branch on the label.
- **Exit** on every MARKETING template: a quick reply labelled exactly `Stop` or `Unsubscribe`, or the footer "Reply STOP to opt out". Only an exact STOP / UNSUBSCRIBE reply unsubscribes; "Not interested" is just a reply (`OptOutNotAutomatic` warning) unless a Journey branch acts on it. Fewer blocks keep the quality rating high.
- **URL** when the conversion happens on the web. Use a fixed link unless the link truly differs per contact; a dynamic ending (`https://agency.example/meet/{{meetingRef}}`) needs `url_example`.
- **Call on WhatsApp** (`whatsapp_call_button: true`) for consultant calls and clinic questions: one tap starts a WhatsApp call. It is the only button. **PHONE_NUMBER** when the team answers a regular line, and it can sit next to other buttons.
- **FLOW** to collect structured answers inside WhatsApp (budget, unit type, preferred slot).
- **COPY_CODE**: the same code for every recipient. For per-person codes, put `{{couponCode}}` in the body.
- Keep quick replies together, either all first or all last. Up to 3 buttons show without "See all options" and render on desktop.

## 5. Real estate: international pre-sale projects

**A. Brochure for any project — UTILITY when the lead asked for it** (one template; the Journey passes each project's PDF in `header_media`)

```json
{
  "name": "project_brochure_en",
  "language": "en",
  "category": "UTILITY",
  "template_group_key": "project_brochure",
  "header_media": {
    "format": "DOCUMENT",
    "media_url": "https://agency.example/brochures/marina-bay.pdf"
  },
  "body": "Hi {{firstName}}, thanks for your interest in *{{projectName}}*.\nHere is the brochure you requested, with floor plans and the payment plan.\nWould you like a 15-minute call with a consultant to go through availability?",
  "buttons": [
    { "type": "QUICK_REPLY", "text": "Book a call" },
    { "type": "QUICK_REPLY", "text": "Send prices" },
    { "type": "QUICK_REPLY", "text": "Not now" }
  ],
  "variable_examples": {
    "firstName": "Layla",
    "projectName": "Marina Bay Residences"
  }
}
```

Adding "exclusive discount" would make it MARKETING.

**B. Project launch — MARKETING, IMAGE render** (reusable: the render and project name change per send)

```json
{
  "name": "project_launch_en",
  "language": "en",
  "category": "MARKETING",
  "template_group_key": "project_launch",
  "header_media": {
    "format": "IMAGE",
    "media_url": "https://agency.example/renders/marina-bay-hero.jpg"
  },
  "body": "Hi {{firstName}}, *{{projectName}}* opens for pre-sale reservations this week.\n🏠 1–3 bed apartments with a flexible payment plan until handover\n📅 Pre-launch prices hold for the first release only\nTap below for the price list and available units.",
  "footer": "Reply STOP to opt out",
  "buttons": [
    { "type": "QUICK_REPLY", "text": "Send price list" },
    { "type": "QUICK_REPLY", "text": "Talk to an advisor" },
    { "type": "QUICK_REPLY", "text": "Stop" }
  ],
  "variable_examples": {
    "firstName": "Omar",
    "projectName": "Marina Bay Residences"
  }
}
```

**C. Webinar chain: invite (MARKETING) → registration confirmation (UTILITY) → reminders (UTILITY)**

```json
{
  "name": "webinar_invite_en",
  "language": "en",
  "category": "MARKETING",
  "template_group_key": "webinar_invite",
  "header_media": {
    "format": "VIDEO",
    "media_url": "https://agency.example/webinars/teaser.mp4"
  },
  "body": "Hi {{firstName}}, join our live investor webinar *Buying off-plan in Europe* on Thu 12 Dec at 6:00 PM (Dubai time).\nWe cover prices, rental demand, payment plans and how buying from abroad works.\nSeats are limited to keep time for live questions.",
  "footer": "Reply STOP to opt out",
  "buttons": [
    { "type": "QUICK_REPLY", "text": "Register me" },
    { "type": "QUICK_REPLY", "text": "Send the recording" },
    { "type": "QUICK_REPLY", "text": "Stop" }
  ],
  "variable_examples": { "firstName": "Omar" }
}
```

A FLOW button ("Reserve my seat") can replace "Register me" when a Published registration Flow exists.

```json
{
  "name": "webinar_reminder_en",
  "language": "en",
  "category": "UTILITY",
  "template_group_key": "webinar_reminder",
  "header_text": "Starting in 1 hour",
  "body": "Hi {{firstName}}, the investor webinar you registered for starts in one hour.\nUse the button below to join from your phone or laptop. You can send your questions in the chat.",
  "buttons": [
    {
      "type": "URL",
      "text": "Join the webinar",
      "url": "https://agency.example/live/{{webinarRef}}",
      "url_example": "dec-europe"
    }
  ],
  "variable_examples": { "firstName": "Layla" }
}
```

Send reminders at T-24h and T-1h with `wait_relative_date` in the Journey. A
reminder stays UTILITY only with date, time and link; "early-bird pricing"
makes it MARKETING. Warm a brand-new template up on a small Segment the day
before: Meta paces new templates, so a first send 1 hour before start can be
held.

**D. Consultant call reminder — UTILITY**

```json
{
  "name": "consult_call_reminder_en",
  "language": "en",
  "category": "UTILITY",
  "template_group_key": "consult_call_reminder",
  "header_text": "Your call on {{callDate}}",
  "body": "Hi {{firstName}}, this is a reminder of your call with {{consultantName}} about {{projectName}}.\nIt takes about 20 minutes and you can join from any device.",
  "buttons": [
    {
      "type": "URL",
      "text": "Join call",
      "url": "https://agency.example/meet/{{meetingRef}}",
      "url_example": "8f2k-layla"
    },
    { "type": "QUICK_REPLY", "text": "Reschedule" }
  ],
  "variable_examples": {
    "callDate": "Thu 12 Dec, 4:00 PM",
    "firstName": "Layla",
    "consultantName": "Nikos",
    "projectName": "Marina Bay"
  }
}
```

**E. "Call your consultant now" — UTILITY, Call on WhatsApp**

```json
{
  "name": "consultant_call_now_en",
  "language": "en",
  "category": "UTILITY",
  "template_group_key": "consultant_call_now",
  "body": "Hi {{firstName}}, {{consultantName}} is available today between 2 and 6 PM to answer your questions about {{projectName}}.\nTap below to call on WhatsApp, no phone credit needed.",
  "whatsapp_call_button": true,
  "variable_examples": {
    "firstName": "Layla",
    "consultantName": "Nikos",
    "projectName": "Marina Bay"
  }
}
```

Confirm that WhatsApp Calling is on for the number before submitting.

**F. Site viewing confirmation — UTILITY.** No LOCATION header: put the address as fixed text or a URL button to the map. `Hi {{firstName}}, your viewing of *{{projectName}}* is confirmed for {{viewingDate}}.\nPlease bring a photo ID for site access.` Buttons: "Confirm", "Reschedule", PHONE_NUMBER "Call the office".

**G. Phase price update for enquirers — MARKETING** (it is retargeting): `Hi {{firstName}}, a quick update on *{{projectName}}*: only a few Phase 1 units remain before prices move to Phase 2 on 15 Jan.\nWant the latest price list?` Buttons: "Yes, send it", "Not now", "Stop".

**H. Matching projects carousel — MARKETING.** See `carousel-and-products.md` §2.

**I. Cold-lead re-engagement after 30–60 days — MARKETING**: `Hi {{firstName}}, are you still looking at property abroad?\nWe've added new payment plans with lower deposits in Cyprus, Berlin and Athens.\nShall I send options that fit your budget?` Buttons: "Send options", "Maybe later", "Stop".

Real-estate guardrails: never promise guaranteed ROI, rental yield, residency or
citizenship approval; say "projected" and "subject to eligibility". Never ask
for passport or bank details in WhatsApp; link to the secure portal.

## 6. Ecommerce

```json
{
  "name": "order_confirmed_en",
  "language": "en",
  "category": "UTILITY",
  "template_group_key": "order_confirmed",
  "body": "Thanks {{firstName}}! Your order from {{storeName}} is confirmed and will ship within 2 business days.\nWe'll message you here as soon as it is on the way.",
  "buttons": [
    {
      "type": "URL",
      "text": "View my order",
      "url": "https://shop.example/account/orders"
    },
    { "type": "QUICK_REPLY", "text": "I have a question" }
  ],
  "variable_examples": { "firstName": "Noura" }
}
```

```json
{
  "name": "welcome_coupon_en",
  "language": "en",
  "category": "MARKETING",
  "template_group_key": "welcome_coupon",
  "body": "Hi {{firstName}}, welcome to {{storeName}}! Here is 10% off your first order with code *WELCOME10*, valid until Sunday 15 Dec.\nTap the button to copy it, then paste it at checkout.",
  "footer": "Reply STOP to opt out",
  "buttons": [
    { "type": "COPY_CODE", "code": "WELCOME10" },
    { "type": "URL", "text": "Shop now", "url": "https://shop.example/new" }
  ],
  "variable_examples": { "firstName": "Noura" }
}
```

| Use            | Category                                         | Format              | Pattern                                                                                                                                                               |
| -------------- | ------------------------------------------------ | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shipped        | UTILITY                                          | text                | `Good news, {{firstName}}: your order is on its way. Track it with the button below.` + URL "Track order"                                                             |
| Abandoned cart | MARKETING (even when the shopper asked)          | IMAGE or carousel   | `Hi {{firstName}}, you left something in your cart. It's still saved for you, and checkout takes under a minute.` + URL to the cart + QUICK_REPLY "I have a question" |
| Back in stock  | MARKETING                                        | `single_product_id` | product photo + `*Name* is back in stock.` + URL "Shop now" (see `carousel-and-products.md` §4)                                                                       |
| Review request | UTILITY only when tied to an order, no incentive | text                | `How was your order, {{firstName}}? Tap a rating below, it takes 5 seconds.` + "Great", "OK", "Not good"                                                              |
| Win-back       | MARKETING                                        | IMAGE               | personal + incentive + real expiry + "Stop"                                                                                                                           |

Store event properties (`orderId`, `cartId`, `value`, `currency`) are filled
only by a Journey triggered by that store event (`EventOnlyMergeTag`). A
Broadcast cannot fill them: use user properties or fixed text there.

## 7. Clinics, restaurants, agencies

```json
{
  "name": "appointment_reminder_en",
  "language": "en",
  "category": "UTILITY",
  "template_group_key": "appointment_reminder",
  "header_text": "Your appointment on {{callDate}}",
  "body": "Hi {{firstName}}, this is a reminder of your appointment with {{consultantName}} at our clinic.\nPlease arrive 10 minutes early and bring your ID card.",
  "buttons": [
    { "type": "QUICK_REPLY", "text": "Confirm" },
    { "type": "QUICK_REPLY", "text": "Reschedule" }
  ],
  "variable_examples": {
    "callDate": "Mon 16 Dec, 10:30 AM",
    "firstName": "Selin",
    "consultantName": "Dr. Aydın"
  }
}
```

No health claims, and never request medical records over WhatsApp.

```json
{
  "name": "table_booking_confirmed_en",
  "language": "en",
  "category": "UTILITY",
  "template_group_key": "table_booking_confirmed",
  "header_text": "Booking for {{callDate}}",
  "body": "Hi {{firstName}}, your table at {{storeName}} is confirmed. We look forward to welcoming you.\nIf your plans change, let us know with the buttons below.",
  "buttons": [
    { "type": "QUICK_REPLY", "text": "Change booking" },
    { "type": "QUICK_REPLY", "text": "Cancel booking" }
  ],
  "variable_examples": {
    "callDate": "Fri 20 Dec, 8:00 PM",
    "firstName": "Marco"
  }
}
```

Menu promotions go in a separate MARKETING template.

- **Clinic check-up campaign (MARKETING):** IMAGE of the clinic, the seasonal check-up with a real price and end date, FLOW or URL "Book a slot" + "Stop".
- **Agency client report ready (UTILITY):** DOCUMENT header with the report PDF (passed per send), `Hi {{firstName}}, your monthly performance report is ready. The highlights are on page 1.` + "Book a review call".

## 8. Self-critique rubric

Score each item 0–2 before you save, and revise below 16/20:

1. The category is unambiguous on the rendered text.
2. The first line is personal and carries the key fact.
3. It reads in 5 lines.
4. One goal and one primary CTA, as a button.
5. 2–4 anchored tags with realistic samples, all fillable by how it is sent.
6. The offer is clear: what, how, until when.
7. MARKETING has a working exit (exact `Stop`/`Unsubscribe` or a STOP footer).
8. The media explains itself, and the text works without it.
9. Native language; every limit respected.
10. No guarantees, sensitive-ID requests, threats or shorteners.
