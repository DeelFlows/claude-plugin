# journey_save_draft: exact input reference

Source of truth: `JourneySpec` in `packages/shared-lib/src/mcp/journeySpec.ts`.
The same catalog is served at `deelflows://blueprints/journeys`
(`stepCatalog`, `rules`). Every JSON block on this page is compiled in CI, so
copy them as they are. `<<template:key>>`, `<<segment:key>>` and
`<<agent:key>>` stand for real ids from `template_list`, `segment_list` and
`agent_list`.

## Contents

- [Tool input](#tool-input)
- [Triggers and run semantics](#triggers-and-run-semantics)
- [Wait steps](#wait-steps)
- [Action steps](#action-steps)
- [Branching steps](#branching-steps)
- [Rules](#rules)
- [Limits and workarounds](#limits-and-workarounds)
- [Reading the result](#reading-the-result)

## Tool input

```json
{
  "name": "Consult reminders - Larnaca Bay",
  "trigger": { "type": "event", "event": "ConsultBooked" },
  "can_run_multiple": false,
  "steps": [
    { "type": "send_template", "template_id": "<<template:consult_confirm>>" },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "start_at",
      "offset_seconds": -3600,
      "if_past": "skip"
    },
    {
      "type": "send_template",
      "template_id": "<<template:consult_reminder_1h>>"
    }
  ]
}
```

- `journey_id` (optional): replace that draft. Only a never-started draft
  can be replaced; anything else is refused and left unchanged.
- `name`: unique in the Workspace.
- **Unknown fields are refused.** A misspelled key (`if_yes`, `unit`,
  `header`, `delay`) returns an error naming the path and the right field,
  and nothing is saved. Use only the fields shown on this page.

## Triggers and run semantics

| Trigger | JSON                                           | Who enters                                                                                                             |
| ------- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Event   | `{"type":"event","event":"WebinarRegistered"}` | Every time the Subscriber performs the event. Name from `event_list`; define custom events with `event_define` first.  |
| Segment | `{"type":"segment","segment_id":"<uuid>"}`     | When the Subscriber joins the Segment; everyone already in it enters when the Journey starts. There is no entry event. |

- **Event triggers start one run per event.** Two bookings make two runs side
  by side, each with its own event data. `can_run_multiple` does not change
  that.
- **`can_run_multiple` matters for Segment triggers only**: true lets a
  Subscriber who left the Segment and joined again run once more; false (the
  default) means once per Subscriber, ever.
- A run never stops early by itself. To stop messaging people who converted,
  put a guard split before each later send (see
  [Limits and workarounds](#limits-and-workarounds)).

Built-in events: `ShopifyCheckoutStarted`, `ShopifyOrderCreated`,
`WooCommerceCheckoutStarted`, `WooCommerceOrderCreated`, `SallaCheckoutStarted`,
`SallaOrderCreated`, `SallaCartAbandoned`, `SallaCartRecovered`,
`MetaLeadCreated`, `DFWhatsAppMessageSent`, `DFWhatsAppMessageDelivered`,
`DFWhatsAppMessageRead`, `DFWhatsAppMessageReplied`, `DFWhatsAppMessageFailed`,
`DFWhatsAppFlowSubmitted`, `DFDealCreated`, `DFDealStageChanged`.

## Wait steps

### wait

Fixed delay in seconds, 1 s to 365 days. `seconds` is the only field: there
is no unit.

```json
{ "type": "wait", "seconds": 86400 }
```

Handy values: 300 (5 min), 3600 (1 h), 7200 (2 h), 82800 (23 h), 86400 (1 d),
172800 (2 d), 259200 (3 d), 604800 (7 d), 1209600 (14 d), 2592000 (30 d).

### wait_local_time

Waits until the next given time in the Subscriber's time zone, optionally only
on some days (0 = Sunday ... 6 = Saturday). Use it as quiet hours before every
marketing send.

```json
{
  "type": "wait_local_time",
  "hour": 10,
  "minute": 30,
  "days_of_week": [1, 2, 3, 4]
}
```

Weekends differ: Fri-Sat in most GCC markets, Sat-Sun in Europe and Turkey.
Avoid Friday midday in Muslim-majority markets and late nights everywhere.

### wait_relative_date

Waits until a time relative to a date the Subscriber holds.

```json
{
  "type": "wait_relative_date",
  "source": "event_property",
  "path": "start_at",
  "offset_seconds": -86400,
  "if_past": "skip"
}
```

- `source`: `"event_property"` (a path in the entry event; event triggers
  only) or `"user_property"` (any trigger; the property must exist in
  `workspace_get` -> `user_properties`, values in ISO 8601).
- `offset_seconds`: negative = before (-86400 is one day before), positive =
  after, 0 = at the time.
- `if_past` (time already passed or date missing): `"skip"` skips the
  **next** step (for "in 4 days" or "tomorrow" reminders), `"send_now"`
  continues at once (for after-the-event steps), `"exit"` ends the run.
- `"skip"` skips exactly ONE step and never a split or `wait_for_segment`.
  The step right after a `"skip"` wait must be the `send_template` it guards.
  Put guard splits and quiet hours **before** the date wait.
  `journey_save_draft` warns with `SkipDoesNotSkipSend`.

## Action steps

### send_template

```json
{
  "type": "send_template",
  "template_id": "<<template:project_brochure>>",
  "name": "Brochure",
  "header_media": {
    "format": "DOCUMENT",
    "media_url": "https://cdn.example.com/larnaca-bay.pdf"
  }
}
```

- `template_id`: from `template_list`. It must be Approved before the Journey
  can start (`TemplateNotApproved`).
- **Variables.** Templates made with `template_save_draft` use named tags
  (`{{firstName}}`, `{{start_local}}`) that fill themselves at send time: from
  the Subscriber's user property of that name, or from the entry event's
  property of that name. Leave `variables` out for them.
  `variables` is only for templates imported from Meta with numbered `{{1}}`
  placeholders. Keys are `variable1`, `variable2`, ... An unbound one shows as
  `UnboundTemplateVariables` and blocks start.

```json
{
  "type": "send_template",
  "template_id": "<<template:imported_reminder>>",
  "variables": {
    "variable1": "{{ user.firstName | default: 'there' }}",
    "variable2": { "kind": "dynamic", "source": "event", "path": "join_url" },
    "variable3": { "kind": "manual", "value": "Larnaca Bay" }
  }
}
```

Give every Liquid value a `| default:`: when it renders empty the raw Liquid
text is sent. `"source": "event"` works under event triggers only.

- **`header_media`** `{format, media_url}`: format equals the template header
  (IMAGE, VIDEO or DOCUMENT); a public https link that does not expire. Needed
  whenever the template has a media header without a stored media link:
  without it Meta refuses every send, so the save reports
  `MissingHeaderMedia` and the Journey cannot start. Also handy to send a
  different photo or brochure per Journey.

### add_tags / remove_tags

```json
{ "type": "add_tags", "tags": ["webinar-registered", "cyprus"] }
```

```json
{ "type": "remove_tags", "tags": ["nurture-slow"] }
```

### set_user_property

Exactly one of `value`, `from_event_path`, `clear`. `property` must be an
existing plain (trait) user property, spelled as in `workspace_get` ->
`user_properties`; create it first with `user_property_create`. The save
refuses unknown or computed properties and `phone`, `subscribed`, `id`,
`anonymousId`. `property: "tags"` replaces all tags (prefer `add_tags`).

```json
{ "type": "set_user_property", "property": "lead_status", "value": "contacted" }
```

```json
{
  "type": "set_user_property",
  "property": "webinar_at",
  "from_event_path": "start_at"
}
```

```json
{ "type": "set_user_property", "property": "promo_code", "clear": true }
```

### deal_upsert

```json
{
  "type": "deal_upsert",
  "match": "update_latest_open",
  "stage": "Contacted",
  "title": "Larnaca Bay - 2BR",
  "value": 320000,
  "currency": "EUR",
  "notes": "Came from the webinar"
}
```

- `match`: `"create"` (always a new Deal) or `"update_latest_open"` (move the
  latest open Deal; create one if none).
- `stage`: spelled exactly as in `pipeline_stages_get` (default pipeline:
  New, Contacted, Viewing, Proposal, Won, Lost). Add stages with
  `pipeline_stages_set` after the Operator agrees.
- `product_id` (a Catalog Product uuid) or `product_from_trigger: true`
  (event triggers only), not both.

### webhook_call

POST to the business's own system (CRM, Slack relay, booking tool), signed
with the Workspace Journey webhook secret.

```json
{
  "type": "webhook_call",
  "url": "https://crm.example.com/hooks/deelflows",
  "headers": [{ "name": "Authorization", "value": "Bearer <token>" }],
  "body_mode": "custom",
  "body_template": "{\"phone\":\"{{contact.phone}}\",\"webinar\":\"{{event.webinar_title}}\",\"run\":\"{{journey.runId}}\"}"
}
```

`body_mode` `"standard"` (default) posts the Journey context. `"custom"`
posts `body_template`: JSON with `{{contact.<property>}}`, `{{event.<path>}}`
and `{{journey.id|nodeId|runId}}` tags (inside quotes they are text, outside
quotes JSON values); it must be valid JSON after rendering. Header values are
stored encrypted and come back masked (`••••••••`) from `journey_list`. On a
re-save a masked value is kept only if the step keeps its position and URL;
otherwise ask for the real value.

### assign_agent

```json
{
  "type": "assign_agent",
  "mode": "ai_agent",
  "agent_id": "<<agent:sales_qualifier>>"
}
```

```json
{ "type": "assign_agent", "mode": "unassign" }
```

`"product_agent"` assigns the agent of the Product in the entry event (event
triggers only). The AI Agent then answers the Subscriber's replies in the
Inbox: questions, qualification, booking.

## Branching steps

A branching step is the **last step of its list**; the continuation goes in
its branches. A missing or empty branch ends the run there.

### split_event

True when the Subscriber performed the event **after this run started**. The
event that started the run does not count. No property filters.

```json
{
  "type": "split_event",
  "event": "ShopifyOrderCreated",
  "name": "Ordered?",
  "if_false": [
    { "type": "send_template", "template_id": "<<template:cart_reminder_2>>" }
  ]
}
```

`DFWhatsAppMessageReplied` is true after a reply to any message since entry.

### split_segment

True when the Subscriber is in the Segment now.

```json
{
  "type": "split_segment",
  "segment_id": "<<segment:opted_in>>",
  "name": "Opted in?",
  "if_true": [
    { "type": "send_template", "template_id": "<<template:project_update>>" }
  ],
  "if_false": [{ "type": "add_tags", "tags": ["needs-opt-in"] }]
}
```

Membership is recomputed a few minutes after data changes. After a write in
the same run (tags, property, Deal) or right after a Form submission, put
`{"type":"wait","seconds":300}` before the split. The save warns with
`SegmentMayBeStale`.

### wait_for_segment

Waits until the Subscriber is in the Segment, or the timeout. **Segment
triggers only.** If they are already in it, it continues at once through
`if_joined`.

```json
{
  "type": "wait_for_segment",
  "segment_id": "<<segment:replied_last_24h>>",
  "timeout_seconds": 1209600,
  "if_joined": [
    {
      "type": "assign_agent",
      "mode": "ai_agent",
      "agent_id": "<<agent:sales_qualifier>>"
    }
  ],
  "if_timeout": [{ "type": "add_tags", "tags": ["dormant"] }]
}
```

## Rules

1. A branching step is the last step of its list (`SplitNotLast`). Wrong:
   `[split_event, send_template]`. Right: put `send_template` inside a branch.
2. Empty or missing branch = the run ends. Repeat steps in both branches when
   both paths need them. A split with both branches empty is flagged
   `EmptySplit`.
3. At most 40 steps in all branches and 3 nested split levels (`TooManySteps`,
   `TooDeep`). Longer programs: two Journeys chained by a tag + Segment
   trigger.
4. Errors save nothing and name a JSON path such as `/steps/4/if_false/1`.
5. **Consent.** A MARKETING send must be guarded by Opt-in: a Segment trigger
   whose Segment requires `subscribed` = true, or the `if_true` of a
   `split_segment` (or `if_joined` of a `wait_for_segment`) on such a
   Segment. An unguarded one is flagged `MarketingSendWithoutOptIn`; the
   Journey send path does not check consent for you.

## Limits and workarounds

| Need                                                    | Not available                                            | Do this instead                                                                                                                                                                                                              |
| ------------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Branch on the button tapped ("Confirm" vs "Reschedule") | The reply event does not carry the button                | Route replies to an AI Agent (`assign_agent`) that handles each intent; or send a WhatsApp Flow whose answers bind to user properties, then `wait` 300 + `split_segment`; or one template per decision with a single action. |
| Wait for a reply, leave early                           | No wait-for-event step                                   | Event trigger: `wait` (e.g. 7200) then `split_event` `DFWhatsAppMessageReplied` (always waits the full time). Segment trigger: `wait_for_segment` on a "replied in the last 24 h" Segment leaves early.                      |
| Fixed calendar date ("18 Dec at 18:00")                 | No absolute-date wait                                    | Put the date on the Subscriber (`set_user_property` with an ISO value, import, or the entry event) and `wait_relative_date`.                                                                                                 |
| Stop when they convert                                  | No exit conditions                                       | `split_event` (purchase or booking event) or `split_segment` (customers Segment) before every later marketing send; continue in `if_false`.                                                                                  |
| Reschedules                                             | A new booking starts a second run; the first keeps going | Have the booking tool send `ConsultBooked` again and guard old reminders with `split_event` `ConsultBooked` ("rebooked since?"); see the consult blueprint.                                                                  |
| A/B test                                                | No experiment split                                      | Two Journeys on two Segments split by an imported property (e.g. `ab_group`); compare `step_stats`.                                                                                                                          |
| Frequency cap                                           | No rate-limit step                                       | Quiet hours + guard splits; keep marketing to 1 a day and 2-4 a week per Subscriber across all Journeys and Broadcasts. `sends_per_subscriber` shows the worst path.                                                         |
| Assign a human                                          | No operator assignment step                              | `assign_agent` to an AI Agent with a handoff rule, plus `deal_upsert` / `webhook_call` so the team sees it.                                                                                                                  |
| Delete a draft                                          | No delete tool                                           | Replace it with `journey_id`, or delete it in the dashboard.                                                                                                                                                                 |

## Reading the result

`journey_save_draft` success means the draft **is saved**, even when `issues`
is not empty. It returns:

- `journey_id`, `status` (always `NotStarted`), `can_run_multiple`.
- `issues` `{severity, code, path, message}`. Codes: `TemplateNotApproved`,
  `UnboundTemplateVariables`, `MissingHeaderMedia` (these three block start),
  `MarketingSendWithoutOptIn`, `SegmentMayBeStale`, `SkipDoesNotSkipSend`,
  `EmptySplit`, `EventNeverFired`, `NoSendStep`. Fix each one by saving again
  with the same `journey_id`.
- `ready_to_activate`: false while a blocking issue remains.
- `sends_per_subscriber` `{max_sends, max_marketing_sends, max_utility_sends}`
  on the longest path.
- `outline` (show it verbatim), `dashboard_url`, `next_step`.

`journey_publish` without `confirmation_id` previews: trigger,
`audience_estimate`, `opted_in` / `not_opted_in` (Segment triggers),
`estimated_max_cost_usd` (everyone in the Segment taking the longest path),
`sends_per_subscriber`, `template_names` and `warnings`. It refuses with
`TemplateNotApproved`, `InvalidInput` (unbound variables, missing header
media, missing template or Segment), `WhatsAppNotConnected`, `QuotaExceeded`
or `JourneyEditedInDashboard`.

`journey_list` with `journey_id` returns the stored `spec`, `stats` and
`step_stats`: per step `node_id`, `path` (same paths as the spec),
`delivered_pct`, `read_pct`, `replied_pct` for sends and `if_false_pct` /
`joined_pct` for branches.
