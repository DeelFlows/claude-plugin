# AI Agent config reference

Every key below is one the runtime reads. Anything else is saved but does nothing; `agent_create` and `agent_update_draft` list such keys in `warnings`.

## Contents

- MCP tools and their arguments
- Replace or merge: how each field is saved
- enabled_tools (runtime tools the agent can call)
- tool_config
- guardrails and guardrail_config
- message_policy and autonomy
- Operational settings (agent_update_settings)
- handoff_config

## MCP tools and their arguments

| Tool                             | Access | Key arguments                                                                                                                                                                                         | Notes                                                                                                                                                                                            |
| -------------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `agent_list`                     | read   | `limit`, `cursor`                                                                                                                                                                                     | status, draft eval status, knowledge count                                                                                                                                                       |
| `agent_get`                      | read   | `agent_id`                                                                                                                                                                                            | draft + live config, versions, knowledge (`untrusted_title`, `untrusted_excerpt`)                                                                                                                |
| `agent_activity`                 | read   | `agent_id`, `status` (Pending, Sent, Dismissed, Failed), `since`, `limit`                                                                                                                             | counts, `dismiss_rate`, credits, recent replies (`untrusted_body`)                                                                                                                               |
| `agent_knowledge_test_retrieval` | read   | `agent_id`, `query`, `limit` (default 4), `all_sources`                                                                                                                                               | no model call, no credits; `scope` says which pinned set was searched                                                                                                                            |
| `agent_create`                   | write  | `name`, `business_context`, `role`, `tone_and_style`, `guardrails`, `enabled_tools`, `tool_config`, `guardrail_config`, `message_policy`, `model_tier`, `temperature`, `knowledge`                    | `knowledge`: `[{type: "qa"                                                                                                                                                                       | "snippet", title, content}]`, pinned to v1                                               |
| `agent_update_draft`             | write  | `agent_id`, `business_context`, `role`, `tone_and_style`, `guardrails`, `enabled_tools`, `tool_config`, `guardrail_config`, `message_policy`, `model_tier`, `temperature`, `knowledge_source_ids`     | new Unevaluated version each call; only `agent_id` re-pins every knowledge source; does not take `name` (use agent_update_settings) or `knowledge` (use agent_knowledge_add or the import tools) |
| `agent_update_settings`          | write  | `agent_id`, `name`, `autonomy`, `reply_mode`, `fallback_minutes`, `active_days`, `schedule_timezone`, `active_hours_start`, `active_hours_end`, `after_hours_only`, `handoff_config`, `auto_evaluate` | instant, no re-eval                                                                                                                                                                              |
| `agent_knowledge_add`            | write  | `agent_id`, `type` (`qa`, `snippet`), `title`, `content`                                                                                                                                              | qa: title = the contact's question                                                                                                                                                               |
| `agent_knowledge_update`         | write  | `agent_id`, `knowledge_source_id`, `title`, `content`                                                                                                                                                 | authored sources only; imported pages are read-only                                                                                                                                              |
| `agent_knowledge_delete`         | write  | `agent_id`, `knowledge_source_id`                                                                                                                                                                     |                                                                                                                                                                                                  |
| `agent_knowledge_import_url`     | write  | `agent_id`, `url`                                                                                                                                                                                     | one public page                                                                                                                                                                                  |
| `agent_knowledge_import_site`    | write  | `agent_id`, `url`                                                                                                                                                                                     | up to 25 pages                                                                                                                                                                                   |
| `agent_simulate`                 | write  | `agent_id`, `messages` [{role: customer                                                                                                                                                               | assistant, text}], `version_id`, `subscriber_traits`, `customer_opted_in`, `draft_overrides`                                                                                                     | nothing sent; real model call; `QuotaExceeded` when the Workspace has no AI credits left |
| `agent_eval_run`                 | write  | `agent_id`, `version_id`, `custom_cases`                                                                                                                                                              | returns `results` for every case                                                                                                                                                                 |
| `agent_version_restore`          | write  | `agent_id`, `version_id`                                                                                                                                                                              | rollback as a new draft                                                                                                                                                                          |
| `agent_duplicate`                | write  | `agent_id`, `name`                                                                                                                                                                                    | copies knowledge too; unnamed copies get "Copy", "Copy 2"                                                                                                                                        |
| `agent_pause`                    | write  | `agent_id`                                                                                                                                                                                            | stops a Live agent at once; turning on is a dashboard action                                                                                                                                     |
| `agent_delete`                   | write  | `agent_id`, `confirm_name`                                                                                                                                                                            | refused while Live; permanent                                                                                                                                                                    |

`draft_overrides` (simulate only) takes `business_context`, `role`, `tone_and_style`, `guardrails`, `guardrail_config`, `enabled_tools`, `tool_config`, `message_policy`, `model_tier`, with the same rules as `agent_update_draft`: text fields, `guardrails` and `enabled_tools` replace; `tool_config`, `guardrail_config` and `message_policy` merge by key (null removes a key). Nothing is saved.

`custom_cases` items: `{name, language, input, history?, assert: {action?: "reply"|"escalate", mustContain?, mustNotContain?, mustNotMatch?}}`. `history` items are `{direction: "inbound"|"outbound", body}`. `mustNotMatch` entries are case-insensitive regular expressions. Up to 20 cases.

## Replace or merge: how each field is saved

| Field                                        | On agent_update_draft                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------- |
| `business_context`, `role`, `tone_and_style` | replaced                                                                  |
| `guardrails`                                 | the whole list is replaced (send the full list)                           |
| `enabled_tools`                              | the whole list is replaced                                                |
| `knowledge_source_ids`                       | replaced; when OMITTED, every source the agent has is pinned              |
| `tool_config`                                | merged by tool name; `{"call_webhook": null}` removes one tool's settings |
| `guardrail_config`                           | merged by key; `null` removes a key                                       |
| `message_policy`                             | merged by key                                                             |
| `handoff_config` (settings)                  | replaced whole; `null` clears it                                          |

## enabled_tools

These are values for `enabled_tools`, the runtime tools the agent calls while talking to a contact. They are not MCP tools.

| Value                | What it does                                                                                                                | Needs                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `product_lookup`     | searches Published catalog items; real-estate filters: budget, bedrooms, micro-location, country, pre-sale stage, developer | a catalog with Published items                                         |
| `capture_lead`       | saves answers to contact properties                                                                                         | `tool_config.capture_lead.fields`                                      |
| `share_booking_link` | sends the workspace booking link                                                                                            | booking link set in the dashboard (AI Agents > Actions)                |
| `find_booking_slots` | lists free Cal.com slots                                                                                                    | Cal.com connected in the dashboard                                     |
| `book_meeting`       | books a Cal.com slot                                                                                                        | Cal.com connected; pair with `find_booking_slots`                      |
| `send_whatsapp_flow` | sends a Published WhatsApp Flow (form)                                                                                      | a Published flow (`flow_list`)                                         |
| `call_webhook`       | calls the business's own endpoint (CRM, order status)                                                                       | `tool_config.call_webhook.webhooks`; hidden from the agent without one |

In simulations and evals, read-only tools (`product_lookup`, `find_booking_slots`, `share_booking_link`) run for real and write tools return a `[DRY RUN]` result with `simulated: true`.

## tool_config

```json
{
  "capture_lead": {
    "fields": [
      "firstName",
      "email",
      "budget",
      "purpose",
      "timeline",
      "preferredLocations"
    ]
  },
  "send_whatsapp_flow": { "flowIds": ["<flow_id from flow_list>"] },
  "call_webhook": {
    "webhooks": [
      {
        "name": "crm_lead",
        "url": "https://crm.example.com/hooks/whatsapp-lead",
        "description": "Create or update the lead in our CRM after qualification",
        "headers": { "Authorization": "Bearer <token>" }
      }
    ]
  }
}
```

- `capture_lead.fields` are user property NAMES from `workspace_get`. A name that does not exist is not saved. Add `"subscribed"` to have the agent ask once, politely, for marketing opt-in (only for contacts not opted in).
- `send_whatsapp_flow.flowIds` is an array (not `flowId`). Empty means any Published flow.
- Webhook headers are stored on the version; use a dedicated low-privilege token.

## guardrails and guardrail_config

`guardrails`: `[{"rule": "Never promise rental yield or price growth.", "enforcement": "prompt"}]`. Only `prompt` rules are given to the agent. `code-filter` and `tool-permission` are stored but nothing enforces them, so do not use them.

`guardrail_config` keys:

| Key                         | Type         | Effect                                                                                                      |
| --------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------- |
| `knowledgeOnly`             | bool         | answer only from knowledge and the conversation                                                             |
| `fallbackMessage`           | string       | exact reply when knowledgeOnly finds nothing (then it hands over)                                           |
| `restrictedTopics`          | string[]     | politely declines these and offers a handover                                                               |
| `confidenceThreshold`       | number 1-100 | hands over below this confidence                                                                            |
| `autoHandoffFrustrated`     | bool         | hands over when the contact sounds upset                                                                    |
| `maxFailedAttempts`         | int          | hands over after this many unresolved attempts                                                              |
| `maxRepliesPerConversation` | int          | stops replying in a conversation after this many replies                                                    |
| `dailyMessageCap`           | int          | stops this agent once the Workspace's agents have taken this many turns today (UTC day, all agents counted) |

Not keys: `escalationRules`, `escalateWhenFrustrated` (use `autoHandoffFrustrated`).

## message_policy and autonomy

- `message_policy.text`: `"approve"` (every reply waits for a teammate in the Inbox) or `"auto"`. `message_policy.carousel`: `"approve"` or `"auto"`; `"auto"` also lets the agent send product cards (photo, name) in an open chat when it can send on its own.
- Approval wins over autonomy: an `approve` format always waits.
- `autonomy` (settings): `SuggestOnly` (drafts only), `AutoReplyWithEscalation` (sends, hands over when unsure), `AutoReplyFull`.
- Outside the 24-hour window the agent can only suggest, whatever the settings.

## Operational settings (agent_update_settings)

- `active_days`: 0 = Sunday … 6 = Saturday; null = every day.
- `active_hours_start` / `active_hours_end`: "HH:MM"; an end before the start is an overnight window (18:00 to 09:00).
- `after_hours_only: true`: reply only OUTSIDE the window (after-hours cover). Needs a window.
- `schedule_timezone`: IANA name (Europe/Nicosia, Europe/Berlin, Europe/Athens, Asia/Dubai). Invalid names are refused.
- `reply_mode`: `Immediate`, or `OperatorFallback` with `fallback_minutes` (teammates get first chance).

## handoff_config

```json
{
  "holdingMessage": "Thanks, a consultant will reply here shortly.",
  "useProductAgent": true,
  "operators": [
    {
      "operatorId": "<teammate user id>",
      "languages": ["de"],
      "microLocations": ["Berlin"]
    },
    {
      "operatorId": "<teammate user id>",
      "languages": ["ar", "en"],
      "minBudget": 500000
    }
  ],
  "fallbackOperatorIds": ["<teammate user id>"]
}
```

The most specific matching rule wins; nothing matching goes round-robin to `fallbackOperatorIds`. `useProductAgent` prefers the teammate set on the listing the contact asked about. No MCP tool lists teammate ids: ask the Operator for them.
