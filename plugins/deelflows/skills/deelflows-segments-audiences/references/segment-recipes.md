# Segment recipes

Copy-ready `segment_preview` inputs. Property and event names are suggestions:
check `workspace_get` / `event_list` and swap in the Workspace's real names
and option spellings before previewing. Each recipe says what it needs.
Preview with `segment_preview`, poll `segment_preview_status { "preview_id" }`
until `ready`, then save with `segment_create`.

Remember: `not_equals`, `not_in`, `has_none` and `negate` also match
Contacts with **no value**. Recipes that must skip empties add an `exists`
condition on the same property.

Why engagement matters on WhatsApp: Meta caps marketing templates per user
and adapts the cap to each person's recent read rate (error 131049). Sending
to the cold tail lowers delivery for everyone, so most recipes start from
engaged, opted-in Contacts.

## Universal (every vertical)

### Marketable base

```json
{ "match": "all", "conditions": [{ "type": "opted_in" }] }
```

### Engaged in the last 30 days

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    { "type": "whatsapp_activity", "activity": "replied", "within_days": 30 }
  ]
}
```

### Readers who never reply (softer CTA, quick-reply buttons)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    { "type": "whatsapp_activity", "activity": "read", "within_days": 30 },
    {
      "type": "whatsapp_activity",
      "activity": "replied",
      "count": { "operator": "exactly", "value": 0 },
      "within_days": 30
    }
  ]
}
```

### Cold 90 days (one win-back, then sunset)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    { "type": "whatsapp_activity", "activity": "delivered", "within_days": 90 },
    {
      "type": "whatsapp_activity",
      "activity": "read",
      "count": { "operator": "exactly", "value": 0 },
      "within_days": 90
    }
  ]
}
```

### Undeliverable (suppress; ask for a new number elsewhere)

```json
{
  "match": "all",
  "conditions": [
    {
      "type": "whatsapp_activity",
      "activity": "failed",
      "count": { "operator": "at_least", "value": 2 },
      "within_days": 30
    }
  ]
}
```

### New leads, last 7 days (needs `leadCreatedAt` datetime)

```json
{
  "match": "all",
  "conditions": [
    {
      "type": "user_property",
      "property": "leadCreatedAt",
      "operator": "within_past",
      "amount": 7,
      "unit": "days"
    }
  ]
}
```

### Import batch check (after a CSV import)

```json
{
  "match": "all",
  "conditions": [
    { "type": "tag", "operator": "has_any", "tags": ["import-2026-12-webinar"] }
  ]
}
```

### Language cohort (needs `language` select: en, ar, tr, el, de, ru…)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "language",
      "operator": "equals",
      "value": "ar"
    }
  ]
}
```

Use one Segment per language and send the template in that language; Arabic
and Turkish copy is not a translation of the English, it is written for that
market.

## Real estate / high-ticket (pre-sale projects, multi-city)

Suggested properties: `buyerType` (select: Investor, End user, Both),
`budgetMax` (number), `budgetCurrency` (select), `preferredLocations`
(multiSelect), `purchaseTimeline` (select: 0-3 months, 3-6 months, 6-12 months,
12+ months, Browsing), `financing` (select), `residencyGoal` (select),
`interestedProject` (select), `consultationAt` (datetime), `leadScore`
(number), `webinarStatus` (select: Registered, Attended, No-show, Replay).
Events: `WebinarRegistered`, `WebinarAttended`, `ConsultationBooked`,
`ConsultationAttended`, `ReservationPaid`.

### Hot investors · Cyprus or Greece · score 70+

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "buyerType",
      "operator": "equals",
      "value": "Investor"
    },
    {
      "type": "user_property",
      "property": "preferredLocations",
      "operator": "has_any",
      "values": ["Limassol", "Paphos", "Larnaca", "Athens"]
    },
    {
      "type": "user_property",
      "property": "leadScore",
      "operator": "greater_than_or_equal",
      "value": 70
    }
  ]
}
```

### Webinar registered, did not attend (send the replay)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "event",
      "event": "WebinarRegistered",
      "within_days": 7,
      "where": [
        {
          "property": "webinar",
          "operator": "equals",
          "value": "limassol-launch-dec"
        }
      ]
    },
    {
      "type": "event",
      "event": "WebinarAttended",
      "count": { "operator": "exactly", "value": 0 },
      "within_days": 7,
      "where": [
        {
          "property": "webinar",
          "operator": "equals",
          "value": "limassol-launch-dec"
        }
      ]
    }
  ]
}
```

### Attended the webinar, no consultation booked (consultation CTA within 2 h)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    { "type": "event", "event": "WebinarAttended", "within_hours": 24 },
    {
      "type": "event",
      "event": "ConsultationBooked",
      "count": { "operator": "exactly", "value": 0 },
      "within_days": 30
    }
  ]
}
```

### Consultation in the next 24 hours (reminder; a utility template)

```json
{
  "match": "all",
  "conditions": [
    {
      "type": "user_property",
      "property": "consultationAt",
      "operator": "within_next",
      "amount": 24,
      "unit": "hours"
    }
  ]
}
```

Reminders for a booked call are service messages: they don't need marketing
Opt-in, but the template must be a utility template.

### Consultation no-show (reschedule today)

```json
{
  "match": "all",
  "conditions": [
    { "type": "event", "event": "ConsultationBooked", "within_days": 7 },
    {
      "type": "event",
      "event": "ConsultationAttended",
      "count": { "operator": "exactly", "value": 0 },
      "within_days": 7
    },
    {
      "type": "user_property",
      "property": "consultationAt",
      "operator": "within_past",
      "amount": 48,
      "unit": "hours"
    }
  ]
}
```

### Budget band 300k–600k in EUR

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "budgetMax",
      "operator": "greater_than_or_equal",
      "value": 300000
    },
    {
      "type": "user_property",
      "property": "budgetMax",
      "operator": "less_than_or_equal",
      "value": 600000
    },
    {
      "type": "user_property",
      "property": "budgetCurrency",
      "operator": "equals",
      "value": "EUR"
    }
  ]
}
```

### Residency-motivated buyers (Golden Visa or PR) from the Gulf or Turkey

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "residencyGoal",
      "operator": "in",
      "values": ["Golden Visa", "Permanent residency"]
    },
    { "type": "country", "countries": ["AE", "SA", "KW", "QA", "TR"] }
  ]
}
```

Use `in` with the positive options, not `not_equals "None"`: a negative
operator would also pull in every Contact who never answered. Bahrain and
Oman are not in the country list (see segment-spec.md); to include them, add
a group with a `nationality` or `market` property condition instead.

### Ready in 90 days with cash or pre-approval

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "purchaseTimeline",
      "operator": "equals",
      "value": "0-3 months"
    },
    {
      "type": "user_property",
      "property": "financing",
      "operator": "in",
      "values": ["Cash", "Mortgage pre-approved"]
    }
  ]
}
```

### Answered the source question, but not from a portal or referral

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    { "type": "user_property", "property": "leadSource", "operator": "exists" },
    {
      "type": "user_property",
      "property": "leadSource",
      "operator": "not_in",
      "values": ["Portal", "Referral"]
    }
  ]
}
```

Without the `exists` line, Contacts with no `leadSource` would match too.

### Pre-sale interest outside the core markets (international roadshow)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "purchaseTimeline",
      "operator": "in",
      "values": ["0-3 months", "3-6 months", "6-12 months"]
    },
    { "type": "country", "countries": ["CY", "GR"], "negate": true }
  ]
}
```

### Everyone except internal staff and partner agents

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    { "type": "user_group", "group": "Staff", "negate": true },
    { "type": "user_group", "group": "Partner agents", "negate": true }
  ]
}
```

Ask for the exact group names first: user groups are not listed by
`workspace_get`.

### Project launch audience (interested in the project or its city)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "group",
      "match": "any",
      "conditions": [
        {
          "type": "user_property",
          "property": "interestedProject",
          "operator": "equals",
          "value": "Marina Residences"
        },
        {
          "type": "user_property",
          "property": "preferredLocations",
          "operator": "has_any",
          "values": ["Limassol"]
        }
      ]
    }
  ]
}
```

### Long-cycle nurture (monthly construction updates)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "purchaseTimeline",
      "operator": "equals",
      "value": "12+ months"
    }
  ]
}
```

Off-plan sales cycles run 6–18 months: design for nurture cadence, not a
30-day funnel.

## Lead scoring (any high-ticket vertical)

There is no built-in score: store `leadScore` (number, 0–100) and
`leadTemperature` (select: Hot, Warm, Cold), written by the AI agent, a
Journey step, or the CRM sync. Starting weights (recalibrate quarterly
against booked consultations and sales):

| Signal                                                     | Points                                    |
| ---------------------------------------------------------- | ----------------------------------------- |
| Budget fits the entry level                                | +25 (within 20% below: +10)               |
| Timeline 0–3 months / 3–6 / 6–12 / 12+                     | +20 / +14 / +8 / +3                       |
| Cash or pre-approved / installment plan / needs mortgage   | +10 / +7 / +3                             |
| Location matches an active project                         | +10                                       |
| Decision maker known                                       | +5                                        |
| Replied in 7 days / attended webinar / booked consultation | +10 / +10 / +15 (engagement capped at 30) |
| 2+ failed deliveries                                       | −15                                       |

Bands: Hot ≥ 70 (a human replies within minutes), Warm 40–69 (nurture +
consultation CTA), Cold < 40 (monthly education).

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "leadTemperature",
      "operator": "equals",
      "value": "Hot"
    }
  ]
}
```

## Ecommerce (RFM without quintiles)

Needs `ordersCount` (number), `totalSpent` (number), `lastOrderAt`
(datetime), or the store's order events. Set the lapse window from the
buying cycle (30–180 days).

### Champions

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "event",
      "event": "ShopifyOrderCreated",
      "count": { "operator": "at_least", "value": 4 },
      "within_days": 365
    },
    { "type": "event", "event": "ShopifyOrderCreated", "within_days": 30 }
  ]
}
```

### Second-order push (one order, 30–60 days ago)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "event",
      "event": "ShopifyOrderCreated",
      "count": { "operator": "exactly", "value": 1 }
    },
    {
      "type": "event",
      "event": "ShopifyOrderCreated",
      "count": { "operator": "exactly", "value": 0 },
      "within_days": 30
    },
    { "type": "event", "event": "ShopifyOrderCreated", "within_days": 60 }
  ]
}
```

### At risk (3+ orders, none in 90 days)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "event",
      "event": "ShopifyOrderCreated",
      "count": { "operator": "at_least", "value": 3 }
    },
    {
      "type": "event",
      "event": "ShopifyOrderCreated",
      "count": { "operator": "exactly", "value": 0 },
      "within_days": 90
    }
  ]
}
```

Swap `ShopifyOrderCreated` for `WooCommerceOrderCreated` or
`SallaOrderCreated`. Win-back order: lead with value (new arrivals,
bestsellers), then an incentive; exclude recent refunds.

### High spenders

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "totalSpent",
      "operator": "greater_than_or_equal",
      "value": 1000
    }
  ]
}
```

## Clinics

Properties: `treatmentInterest` (multiSelect), `lastVisitAt` (datetime),
`nextDueAt` (date), `appointmentAt` (datetime).

### Appointment tomorrow (utility reminder)

```json
{
  "match": "all",
  "conditions": [
    {
      "type": "user_property",
      "property": "appointmentAt",
      "operator": "within_next",
      "amount": 36,
      "unit": "hours"
    }
  ]
}
```

### Recall due this month

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "nextDueAt",
      "operator": "between",
      "start": "2026-12-01",
      "end": "2026-12-31"
    }
  ]
}
```

### Interested in a treatment, no consultation yet

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "treatmentInterest",
      "operator": "has_any",
      "values": ["Implants", "Invisalign"]
    },
    {
      "type": "event",
      "event": "ConsultationBooked",
      "count": { "operator": "exactly", "value": 0 }
    }
  ]
}
```

## Restaurants

Properties: `visitsCount` (number), `lastVisitAt` (datetime), `birthday`
(date), `branch` (select), `dietary` (multiSelect).

### Birthday on a given day (8 December, any year)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "birthday",
      "operator": "day_month",
      "value": "2000-12-08"
    }
  ]
}
```

`day_month` compares month and day only, so the year in `value` is ignored.
The day is fixed when the Segment is saved: a Segment has no rolling "today".
For an automatic message on every Contact's birthday, build it as a Journey
that waits on the `birthday` date property (deelflows-journey-architect), not
as a Segment edited daily.

### Regulars of one branch

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "branch",
      "operator": "equals",
      "value": "Marina"
    },
    {
      "type": "user_property",
      "property": "visitsCount",
      "operator": "greater_than_or_equal",
      "value": 5
    }
  ]
}
```

### Lapsed guests (no visit in 60 days)

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "visitsCount",
      "operator": "greater_than_or_equal",
      "value": 2
    },
    {
      "type": "event",
      "event": "VisitCompleted",
      "count": { "operator": "exactly", "value": 0 },
      "within_days": 60
    }
  ]
}
```

### Guests without dietary restrictions, for a set menu

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "branch",
      "operator": "in",
      "values": ["Marina", "Old Town"]
    },
    {
      "type": "user_property",
      "property": "dietary",
      "operator": "has_none",
      "values": ["Vegan", "Nut allergy"]
    }
  ]
}
```

`has_none` includes guests who never told you their diet: mention that in the
preview so the copy still offers alternatives.

## Multilingual cohorts (en / ar / tr)

One Segment per language keeps templates and Journeys simple. Needs the
`language` select; the values are language codes, so the rule is the same
whatever language the Operator speaks.

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    {
      "type": "user_property",
      "property": "language",
      "operator": "in",
      "values": ["ar"]
    },
    {
      "type": "user_property",
      "property": "consultationAt",
      "operator": "within_next",
      "amount": 48,
      "unit": "hours"
    }
  ]
}
```

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    { "type": "user_property", "property": "language", "operator": "exists" },
    {
      "type": "user_property",
      "property": "language",
      "operator": "not_in",
      "values": ["en", "ar", "tr"]
    }
  ]
}
```

- The second recipe finds Contacts whose language has no template yet; drop
  the `exists` line to also catch Contacts with no language at all (they get
  the default-language template).
- Do not infer language from country: +971 and +90 numbers include many
  English speakers. Fill `language` from the first reply, the Flow, or the
  ad's locale.
- Requests may arrive in Arabic ("العملاء المهتمين بالفلل في دبي") or Turkish
  ("İstanbul'da daire arayan yatırımcılar"): map the words to the Workspace's
  English option values, and show the Operator the plan in their language.

## Delivery guardrails to mention with any marketing audience

- Exclude Contacts who got any WhatsApp message in the last 48 hours:
  `{ "type": "whatsapp_activity", "activity": "sent", "count": { "operator": "exactly", "value": 0 }, "within_hours": 48 }`.
  This counts service messages too; to exclude only a marketing send, tag
  the Contacts from that Journey and add `{ "type": "tag", "operator": "has_none", "tags": [...] }`.
- +1 US numbers do not receive marketing templates; utility and in-window
  replies only.
- After repeated `failed`, stop sending and ask for another number through
  another channel.
- Frequency: about 2 marketing messages a week for engaged Contacts, about
  2 a month for cold ones.
