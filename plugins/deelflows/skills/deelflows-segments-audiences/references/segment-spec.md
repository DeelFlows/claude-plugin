# Segment spec reference

The exact input of `segment_preview` (and the `spec` that
`segment_list { "segment_id" }` returns). Source of truth:
`packages/shared-lib/src/mcp/segmentSpec.ts`.

```json
{
  "match": "all",
  "conditions": [ <condition or group>, ... ]
}
```

- `match`: `"all"` (every condition) or `"any"` (one is enough).
- 1 to 10 top-level entries; each entry is a condition or one `group`.
- A `group` holds 1 to 10 conditions and **cannot contain a group**.
- At most 40 leaf conditions in all (a country list counts one per country).

## Condition shapes

### `opted_in`

```json
{ "type": "opted_in" }
```

Contacts whose Opt-in is on. Add it to every marketing audience.

### `user_property`

```json
{
  "type": "user_property",
  "property": "budgetMax",
  "operator": "greater_than_or_equal",
  "value": 300000
}
```

Operators by the property's type (from `workspace_get`):

| Property type      | Operators                                                                                                                    | Value fields                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| text, phone, email | `equals`, `not_equals`, `in`, `not_in`, `exists`                                                                             | `value` (string); in / not_in: `values`                               |
| select             | `equals`, `not_equals`, `in`, `not_in`, `exists`                                                                             | `value` = one option, exact spelling; in / not_in: `values` = options |
| number             | `equals`, `not_equals`, `in`, `not_in`, `greater_than`, `greater_than_or_equal`, `less_than`, `less_than_or_equal`, `exists` | `value` (number); in / not_in: `values` as strings, e.g. `["1", "2"]` |
| boolean            | `equals`, `exists`                                                                                                           | `value`: `true` / `false`                                             |
| date               | `before`, `after`, `on`, `day_month`, `between`, `exists`                                                                    | `value` `"YYYY-MM-DD"`; between: `start`, `end`                       |
| datetime           | date operators + `within_next`, `within_past`                                                                                | `amount` 1–3650, `unit` `"hours"` \| `"days"`                         |
| multiSelect, tags  | `has_any`, `has_all`, `has_none`, `exists`                                                                                   | `values`: [options]                                                   |

Examples:

```json
{ "type": "user_property", "property": "preferredLocations", "operator": "has_any", "values": ["Limassol", "Paphos"] }
{ "type": "user_property", "property": "consultationAt", "operator": "within_next", "amount": 24, "unit": "hours" }
{ "type": "user_property", "property": "birthday", "operator": "day_month", "value": "2000-12-08" }
{ "type": "user_property", "property": "lastVisitAt", "operator": "between", "start": "2026-01-01", "end": "2026-06-30" }
{ "type": "user_property", "property": "email", "operator": "exists" }
{ "type": "user_property", "property": "purchaseTimeline", "operator": "in", "values": ["0-3m", "3-6m"] }
{ "type": "user_property", "property": "buyerType", "operator": "not_in", "values": ["agent", "broker"] }
```

- `in` = any of the `values` (one condition instead of a group of `equals`);
  `not_in` = none of them. Each value counts toward the 40-leaf limit.

- `day_month` compares month and day and ignores the year (birthdays,
  anniversaries). The day itself is fixed; a Segment has no rolling "today".
- `before` / `after` / `on` / `between` take fixed calendar dates
  (`YYYY-MM-DD`, UTC) that do not move after saving. "More than 90 days ago"
  as `before` today-minus-90 is right only on the day it is saved. For a
  rolling rule, prefer an event with a window
  (`count` `exactly 0` + `within_days: 90`), or `within_past` on a datetime
  for "in the last N days".
- **Negative operators include Contacts with no value.** `not_equals`,
  `not_in`, `has_none` (and `negate` on `user_group` / `country`) also match
  every Contact whose property is empty or was never set. "Has a buyer type,
  but not agent" needs two conditions:

  ```text
  { "type": "user_property", "property": "buyerType", "operator": "exists" }
  { "type": "user_property", "property": "buyerType", "operator": "not_equals", "value": "agent" }
  ```

- A computed (event-derived) property cannot be used; the error says so. Use an
  `event` condition.

### `event`

```json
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
```

- `count.operator`: `at_least` (default, value 1), `at_most`, `exactly`,
  `not_exactly`, `more_than`, `fewer_than`. "Did not" = `exactly 0`.
- Window: `within_days` (1–3650) **or** `within_hours` (1–8760). Omit both
  for "ever".
- `where`: up to 5 filters on event properties; all must hold.
  String properties: `equals`, `not_equals`, `exists`. Number: also the four
  comparisons. Boolean: `equals`, `exists`.
- Built-in store events: `ShopifyOrderCreated`, `WooCommerceOrderCreated`,
  `SallaOrderCreated` (and their checkout events: check `event_list`). There
  is no generic `OrderCompleted`; custom events must be defined with
  `event_define` first.

### `whatsapp_activity`

```json
{ "type": "whatsapp_activity", "activity": "replied", "count": { "operator": "exactly", "value": 0 }, "within_days": 30 }
{ "type": "whatsapp_activity", "activity": "read", "template_id": "<template_id from template_list>", "within_days": 7 }
{ "type": "whatsapp_activity", "activity": "failed", "count": { "operator": "at_least", "value": 2 }, "within_days": 30 }
```

- `activity`: `sent`, `delivered`, `read`, `replied`, `failed`, `not_read`.
  `not_read` = delivered and still unread after the Workspace's not-read
  window. **No `clicked`.**
- Optional `template_id`, `count`, `within_days` / `within_hours`.

### `tag`

```json
{ "type": "tag", "operator": "has_any", "tags": ["webinar-dec-2026"] }
```

`has_any`, `has_all`, `has_none`. The list goes in `tags`, not `values`.
`has_none` includes Contacts with no tags at all. Tags are additive labels;
good for import batches and "already handled" markers.

### `user_group`

```json
{ "type": "user_group", "group": "Wholesale" }
{ "type": "user_group", "group": "Staff", "negate": true }
```

`negate: true` = everyone not in the group (including Contacts in no group).

### `country`

```json
{ "type": "country", "country": "CY" }
{ "type": "country", "countries": ["CY", "GR", "AE", "SA"] }
{ "type": "country", "countries": ["US", "GB"], "negate": true }
```

From the phone's calling code (every +1 = US, every +7 = RU). Give `country`
or `countries`, not both. Only these codes can be matched: AE, AR, BR, CL,
CO, CY, DE, EG, ES, FR, GB, GR, ID, IL, IN, IT, JO, KW, MA, MX, MY, NG, NL,
PE, PH, PK, PT, QA, RU, SA, TR, US, ZA. Any other code (e.g. BH, OM, LB, AT,
CH) is refused: use a user property such as `market` for those. The
Workspace also needs a `country` user property; the error says so if it is
missing. `negate: true` = phone outside every listed country.

### `group`

```json
{
  "type": "group",
  "match": "any",
  "conditions": [
    { "type": "tag", "operator": "has_any", "tags": ["vip"] },
    {
      "type": "user_property",
      "property": "budgetMax",
      "operator": "greater_than_or_equal",
      "value": 500000
    }
  ]
}
```

## Full example: "opted-in leads in Cyprus or Greece, VIP or budget ≥ 500k, who never replied in 30 days"

```json
{
  "match": "all",
  "conditions": [
    { "type": "opted_in" },
    { "type": "country", "countries": ["CY", "GR"] },
    {
      "type": "group",
      "match": "any",
      "conditions": [
        { "type": "tag", "operator": "has_any", "tags": ["vip"] },
        {
          "type": "user_property",
          "property": "budgetMax",
          "operator": "greater_than_or_equal",
          "value": 500000
        }
      ]
    },
    {
      "type": "whatsapp_activity",
      "activity": "replied",
      "count": { "operator": "exactly", "value": 0 },
      "within_days": 30
    }
  ]
}
```

## Preview → save contract

```text
segment_preview { match, conditions }        → { preview_id, status: "computing", expires_at }
segment_preview_status { preview_id } (poll) → { status: "ready", size, opted_in, not_opted_in, opt_in_split_estimated, sample[≤5] }
segment_create  { preview_id, name, description? } → { segment_id, status: "Running", already_saved }
segment_list    { segment_id }               → rules as spec + per-country message rates
```

- `segment_preview_status` is read-only; polling with
  `segment_preview { "preview_id" }` also works but counts as a write call.
- One preview computes per Workspace at a time (`SegmentComputing`).
- A preview lasts one hour and belongs to the connection that made it.
- `segment_create` refuses a preview that is not `ready` yet.
- Name taken → call `segment_create` again with the same `preview_id` and a
  new name.

## What a spec cannot express (and the workaround)

| Need                                      | Workaround                                                                                                                                                                           |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Groups inside groups                      | Tag the inner audience (import tag or Journey "update contact"), then test the tag                                                                                                   |
| "Property is empty" (only the empty ones) | No `not exists` operator. Fill a default (e.g. `buyerType = unknown`) on import, or tag Contacts missing it. Negative operators include empties but also everyone with another value |
| Text contains / starts with               | Normalise into a select or tag on import                                                                                                                                             |
| In another Segment                        | No Segment-membership condition: copy that Segment's conditions (read them with `segment_list { "segment_id" }`) or tag its members                                                  |
| Date of an event property                 | Store the date on a datetime user property instead                                                                                                                                   |
