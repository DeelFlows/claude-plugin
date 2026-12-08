# Handoff and in-chat qualification

## Qualification (BANT+, one question per message)

Give value first (answer their question), then ask the next missing item: one question per message, at most 8-10 in the whole conversation, never re-asking what the thread, notes, tags or properties already hold. Ask purpose and location before budget (budget 3rd or 4th). Never ask nationality, religion or age, and never tell the customer they are "qualified" or "unqualified". Save each answer as soon as you have it, so a dropped conversation still leaves data:

```json
subscriber_upsert {"subscribers": [{"phone": "+971501234567", "properties": {"budgetMax": 400000, "purchaseTimeline": "3-12 months"}, "add_tags": ["investor"]}]}
```

Property names must already exist (`workspace_get` lists them); create missing ones with the `deelflows-contacts-pipeline` skill. Values are type-checked: numbers may carry currency codes and k/m ("400k"), dates are YYYY-MM-DD, select values must be one of the options. If the reply is a `confirmation` preview or `WouldReachSubscribers`, a running Journey would react: show it and call `subscriber_apply` only after the Operator approves.

### Real estate question bank (pre-sale / off-plan, international buyers)

| Item                 | Question                                                                                   | Answer type                                |
| -------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------ |
| Purpose              | "Are you buying to live in, as a holiday home, or as an investment?"                       | Live / Holiday / Invest                    |
| Location             | "Which city interests you most: Limassol, Paphos, Berlin, Athens, or open to suggestions?" | list                                       |
| Unit                 | "What size are you considering?"                                                           | Studio, 1BR, 2BR, 3BR+, Villa              |
| Budget               | "What budget range are you working with?"                                                  | bands in EUR, plus "Not sure yet"          |
| Financing            | "Cash, developer payment plan, or mortgage?"                                               | 3 options                                  |
| Timeline             | "When would you like to purchase?"                                                         | < 3 months / 3-12 months / Just exploring  |
| Authority            | "Will anyone else be part of the decision?"                                                | Just me / With partner or family / Company |
| Residency (optional) | "Is residency or a Golden Visa part of your goal?"                                         | yes / no (never promise outcomes)          |
| Next step            | "Would a 20-minute Zoom with a consultant, or our next webinar, suit you better?"          | Zoom / Webinar                             |

Other verticals: clinics (treatment, when, insurance or self-pay, patient or guardian), ecommerce (product, size, budget, delivery date), restaurants (party size, date and time, occasion, dietary needs), agencies (company size, current channel, monthly volume, decision maker, start date).

### Scoring and routing (default, tune per Workspace)

- Timeline < 3 months +30, 3-12 months +15
- Budget inside the inventory +25, above the top band +30 (high value)
- Cash or payment plan +15, mortgage pre-approved +15
- Decision maker present +10
- Asked for a call, viewing or brochure +20
- "Just looking" -10

| Score      | Route                                                                                                                                                                                                |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| >= 60 hot  | Hand to the consultant by name (below), offer 2 call slots in the customer's time zone, `pipeline_stage` "Consultation Booked" (or the Workspace's equivalent), `deal_create` for the unit they want |
| 30-59 warm | Invite to the next webinar (template with date variables), tag `webinar-invited`, stage "Nurture" or similar                                                                                         |
| < 30       | Nurture journey; close politely if out of scope                                                                                                                                                      |

## Webinar flow (real estate example)

1. Registration (form, ad or reply) -> tag `webinar-registered`, stage "Webinar Registered".
2. Reminders 24h and 1h before -> a Journey with a UTILITY template (`deelflows-journey-architect` skill), not manual replies.
3. After the webinar, triage `conversation_list {"tags": ["webinar-registered"], "conversation_status": "open", "limit": 30}` and page with `next_offset` until `total_matches` is covered (a webinar can have 100+ registrants; never stop at the first page):
   - window open -> personal follow-up referencing their question (reply-writing.md example)
   - window closed -> post-webinar MARKETING template with the replay or booking link
4. Attended and asked for a call -> stage "Webinar Attended" -> hot route above.

## Consultant call (Zoom) booking

- Offer two concrete slots in the customer's zone and the consultant's zone.
- Zoom or webinar-platform links are refused in free-form replies unless that host is already in use (Workspace website, booking link, or an Approved template). Durable fix: set the Workspace booking link to the consultant's scheduler, or use an Approved template whose URL button carries the meeting link.
- After the customer picks a slot, hand the thread to the consultant by name:
  1. `conversation_team_list {}` → find the consultant's `operator_id` (if two names match, ask; `open_conversations` shows their load).
  2. `conversation_update {"conversation_id": "<conversation_id>", "assigned_operator": "<operator_id>", "assigned_agent_id": null, "pipeline_stage": "Consultation Booked"}` (if a teammate already owns it, ask first, then add `"take_from_teammate": true`).
  3. `conversation_note_add` with the handoff note below and `"mention_operator_ids": ["<operator_id>"]` so the consultant gets a mention badge.
  4. Read back with `conversation_get`: `assigned_operator_name` is the consultant and `ai_agent_state` is `stopped`.
- Reminders before the call (24h and 1h, with Confirm / Reschedule buttons) belong in a Journey with UTILITY templates, not in manual replies.

## Handoff note template (`conversation_note_add`)

```
HANDOFF - {reason: wants a call | complaint | legal question | high value}
Who: {first name}, {city/country}, {language}; source: {ad name / webinar / organic}
Wants: {need in one line}
BANT: Budget {band or ?} | Authority {self / with partner / company} | Need {unit, purpose} | Timeline {when}
Financing: {cash / payment plan / mortgage / ?}
Asked but unanswered: {question}
Promised: {e.g. brochure sent, call Thu 18:00 Dubai}
Sentiment: {positive / neutral / negative}; Window: {open until HH:MM / closed}
Next step: {one action}
Do NOT: {e.g. re-ask budget; promise rental yield or visa outcome}
```

After the note: if a human takes over, `conversation_update {"conversation_id": "<conversation_id>", "assigned_operator": "me", "assigned_agent_id": null}` so no AI Agent replies on this thread, including the default agent on a thread none was assigned to. Tell the customer a person is joining, when (an honest time based on business hours), and that they will not need to repeat themselves. "Asked but unanswered" questions are knowledge gaps: offer to add the answer to the AI Agent's knowledge with the `deelflows-ai-agent-architect` skill.

## Summary format (when the Operator asks "what's going on with X")

```
SYNOPSIS: 1-2 sentences: what they want and where it stands.
CUSTOMER: name, location, language, source
NEED:
QUALIFICATION: budget | authority | timeline | financing
OPEN QUESTIONS:
COMMITMENTS: anything promised, with dates and times
SENTIMENT: positive | neutral | negative (+ 3-word reason)
NEXT STEP: one recommended action
```

Use only facts from the thread and notes; write "?" for unknowns. Write the summary in the Operator's language whatever the customer's language, quote exact numbers and dates, and keep it under 8 lines.

## Other verticals: handoff triggers

| Vertical     | Hand to a human when                                                                                                       |
| ------------ | -------------------------------------------------------------------------------------------------------------------------- |
| Real estate  | asks for a call or viewing, budget known and timeline < 3 months, legal / tax / residency question, reservation or payment |
| Ecommerce    | refund, wrong or damaged item, delivery late beyond promise, bulk / B2B order                                              |
| Clinic       | symptoms, results, pain or urgency words, insurance disputes                                                               |
| Restaurant   | group of 10+, event booking, allergy that needs the kitchen, complaint                                                     |
| Agency (B2B) | asks for a proposal, decision maker present, start date within a month                                                     |
