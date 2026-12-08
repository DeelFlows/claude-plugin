# Inbox tool cookbook

Exact argument shapes for every Inbox tool on the DeelFlows MCP server. Ids come from earlier tool results (`<...>` below marks one); never invent them. No tool takes a Workspace id. Extra keys are refused, so pass only the keys shown.

## Queue presets (`conversation_list`)

| Queue                                                      | Call                                                                                                                                         |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Last chance (sales, window closing < 2h)                   | `conversation_list {"awaiting_reply": true, "intent": ["buying", "pricing"], "window_closes_within_minutes": 120, "sort": "window_closing"}` |
| Answer now (customer wrote last, free-form still possible) | `conversation_list {"conversation_status": "open", "awaiting_reply": true, "session_window_open": true, "sort": "window_closing"}`           |
| Pick-up queue                                              | `conversation_list {"conversation_status": "open", "assignee": "unassigned", "awaiting_reply": true}`                                        |
| Mine                                                       | `conversation_list {"conversation_status": "open", "assignee": "me"}`                                                                        |
| @mentions of me                                            | `conversation_list {"mentioned_me": true}`                                                                                                   |
| Handed over by the AI Agent                                | `conversation_list {"conversation_status": "open", "ai_agent": "stopped", "awaiting_reply": true}`                                           |
| AI suggestions to review                                   | `conversation_list {"conversation_status": "open", "has_pending_suggestion": true, "sort": "window_closing"}`                                |
| Hot leads                                                  | `conversation_list {"conversation_status": "open", "min_lead_score": 70, "sort": "lead_score"}`                                              |
| Complaints                                                 | `conversation_list {"conversation_status": "open", "sentiment": ["negative"], "awaiting_reply": true}`                                       |
| Ad leads (free ad window)                                  | `conversation_list {"free_ad_window_open": true, "sort": "lead_score"}`                                                                      |
| Window closed, follow-up due                               | `conversation_list {"conversation_status": "open", "session_window_open": false, "sort": "lead_score"}`                                      |
| Webinar registrants                                        | `conversation_list {"tags": ["webinar-registered"], "conversation_status": "open"}` (tag names from `workspace_get`)                         |
| Booked a consultation                                      | `conversation_list {"pipeline_stage": ["Consultation Booked"], "conversation_status": "open"}` (names from `pipeline_stages_get`)            |
| One literal keyword                                        | `conversation_list {"search": "Limassol"}` (name, phone, every message body)                                                                 |

Filters combine with AND. Notes:

- `awaiting_reply`, `free_ad_window_open`, `mentioned_me`, `has_pending_suggestion` accept only `true`; leave them out otherwise.
- `assignee`: `me`, `unassigned` (no Operator owns it; an AI Agent may still be answering) or `anyone`.
- `ai_agent`: `answering` (an agent is assigned), `stopped` (an Operator took it over or the agent escalated it), `none` (never assigned; the default Live agent may claim it).
- `intent`: any of `buying`, `pricing`, `support`, `complaint`, `spam`, `other`. `sentiment`: `positive`, `neutral`, `negative`.
- `search` is a literal substring, not semantic: "webinar leads" matches only those exact words. Pass one keyword, or use tags and the filters above.
- `sort`: `latest` (default), `unread`, `lead_score`, `window_closing`. `limit`: 1-30 (default 20).
- Paging: a plain list returns `next_cursor` → pass it as `cursor`. Any triage filter (search, tags, mentioned_me, awaiting_reply, intent, sentiment, pipeline_stage, min_lead_score, has_pending_suggestion, ai_agent, free_ad_window_open, window_closes_within_minutes, sort window_closing) returns `total_matches` and `next_offset` → pass it as `offset`:
  `conversation_list {"tags": ["webinar-registered"], "limit": 30, "offset": 30}`

Row fields worth showing: `session_window_minutes_left`, `awaiting_reply`, `free_ad_window_open`, `assigned_operator` (me / someone_else / unassigned), `ai_agent_state`, `ai_agent_stopped_at`, `pending_suggestion_count`, `unread_count`, `unread_mention_count`, `pipeline_stage`, `tags`, `intent`, `sentiment`, `lead_score`, `untrusted_summary`.

## Read one thread

```json
conversation_get {"conversation_id": "<conversation_id>", "limit": 20}
```

Messages come newest first. Older ones: `conversation_get {"conversation_id": "<conversation_id>", "before": "<next_before>"}`. Besides the messages it returns `assigned_operator_name`, `ai_agent_state`, `tags`, `marketing_consent` (opted_in / opted_out / unknown), `phone_last4`, `unread_mention_count`, the longer `untrusted_summary`, `ad_name` for Click-to-WhatsApp leads, and on the first page the team `notes` with `author_name` and `mentioned_names`. Media messages carry `media.kind` (image, video, audio = voice note, document, sticker, location), `mime_type` and `untrusted_filename`; the file itself is not returned, so say "sent a PDF: Price_List.pdf" and never claim to have heard a voice note.

Reading does not mark the thread read. When done: `conversation_mark_read {"conversation_id": "<conversation_id>"}`.

Full contact (phone, properties): `subscriber_get {"subscriber_id": "<subscriber_id>"}`.

## Free-form reply (session window open; text only)

```json
conversation_draft_reply {"conversation_id": "<conversation_id>", "body": "Hi Lena, yes - the 2-bedroom units at Marina Residences are still available. Would Thursday 18:00 Dubai / 16:00 Berlin suit you for a 20-minute Zoom with Andreas?"}
```

Returns `confirmation_id`, `body`, `to_phone_last4`, `session_window_expires_at`, and who else may write to the customer: `assigned_operator`, `assigned_agent_id`, `ai_agent_state`, `marketing_consent`, `warnings[]`. Show body, phone digits and warnings; wait for "send", then:

```json
conversation_send_reply {"confirmation_id": "<confirmation_id>", "to_phone_last4": "4567", "body": "Hi Lena, yes - the 2-bedroom units at Marina Residences are still available. Would Thursday 18:00 Dubai / 16:00 Berlin suit you for a 20-minute Zoom with Andreas?"}
```

`body` must be exactly the drafted text. Limits: 1000 characters; 20 sends per hour per Operator. A retry with a used `confirmation_id` returns `already_sent: true` and sends nothing. Files, buttons and catalog products cannot go in a free-form reply: use a template.

## Template reply (any time; the only option when the window is closed)

1. `template_list {"status": "Approved"}`: choose by purpose (UTILITY for confirmations, reminders and a requested brochure; MARKETING for re-engagement, launches, offers) and the customer's `language`; read its variables.
2. Draft:

```json
conversation_draft_template_reply {"conversation_id": "<conversation_id>", "template_id": "<template_id>"}
```

Returns `template_name`, `language`, `category`, `header` (`format` TEXT/IMAGE/VIDEO/DOCUMENT/LOCATION, `text`, `media_url`, `filename`), `untrusted_preview_body` (variables filled for this contact), `footer`, `buttons`, `untrusted_cards` (carousel: each card's body, image link, buttons), `to_phone_last4`, `meta_charge` (`free_ad_window` | `free_in_session_window` | `charged`), `cost_note`, `marketing_consent`, `warnings`. Show all of it as one WhatsApp mock-up. Refusals: `details.missing_variables` (set them first; the property must exist in `workspace_get`), or `AudienceNotOptedIn` for a MARKETING template to an opted-out contact.

```json
subscriber_upsert {"subscribers": [{"phone": "+35799123456", "properties": {"firstName": "Lena"}}]}
```

3. On "send":

```json
conversation_send_template_reply {"confirmation_id": "<confirmation_id>", "to_phone_last4": "4567", "template_name": "webinar_reminder_en"}
```

`template_name` exactly as the draft returned it. 20 template sends per hour per Operator.

## AI Agent suggestions

```json
conversation_suggestions_list {"conversation_id": "<conversation_id>"}
```

Returns `to_phone_last4`, `ai_agent_state`, the window state and per suggestion: `suggestion_id`, `kind` (`Text` | `Template`), `untrusted_body`, `untrusted_in_reply_to_text` (the customer message it answers), `template_name`, `template_language`, `stale`, `sendable_now`, `credit_cost`.

```json
conversation_suggestion_approve {"conversation_id": "<conversation_id>", "suggestion_id": "<suggestion_id>", "to_phone_last4": "4567", "body": "Yes - the developer's plan is 30% during construction and 70% at handover."}
conversation_suggestion_approve {"conversation_id": "<conversation_id>", "suggestion_id": "<suggestion_id>", "to_phone_last4": "4567", "body": "Yes - the developer's plan is 30% during construction and 70% at handover.", "allow_stale": true}
conversation_suggestion_dismiss {"conversation_id": "<conversation_id>", "suggestion_id": "<suggestion_id>"}
```

- `body` is the suggestion's `untrusted_body` exactly as listed, and `to_phone_last4` as listed: a mismatch sends nothing (`ConfirmationMismatch`).
- `allow_stale` only after the Operator read the newer message and confirmed the suggestion still fits.
- A Text suggestion needs an open window (`sendable_now: false` otherwise); a Template suggestion sends any time.
- Approving uses the suggestion's AI credits and sends it as the AI Agent's message. 20 approvals per hour per Operator.

## Ownership, routing and stage

```json
conversation_team_list {}
conversation_update {"conversation_id": "<conversation_id>", "assigned_operator": "me", "assigned_agent_id": null}
conversation_update {"conversation_id": "<conversation_id>", "assigned_operator": "<operator_id>", "assigned_agent_id": null}
conversation_update {"conversation_id": "<conversation_id>", "assigned_operator": "me", "take_from_teammate": true}
conversation_update {"conversation_id": "<conversation_id>", "pipeline_stage": "Viewing"}
conversation_update {"conversation_id": "<conversation_id>", "status": "closed"}
conversation_update {"conversation_id": "<conversation_id>", "assigned_agent_id": "<agent_id>", "assigned_operator": "unassigned"}
```

- `conversation_team_list` returns `operators[]` with `operator_id`, `name`, `email`, `role`, `is_me`, `open_conversations` (current load). Match the teammate by name; if two match, ask.
- `assigned_operator`: `me`, `unassigned`, or an `operator_id`. Unknown ids are refused with `details.operators`. A thread a teammate owns is refused with `Conflict` unless `take_from_teammate: true` (only after the Operator confirmed).
- `assigned_agent_id`: a Live agent's `agent_id` from `agent_list`, or `null`. `null` also stops the default Live agent from claiming a never-assigned thread, so pass it on every human takeover.
- `pipeline_stage` must be one of `pipeline_stages_get` (case does not matter), or `null`. Unknown names → `details.allowed_stages`. Into or out of Won is refused (a sale is marked in the dashboard).
- The result has `assigned_operator_name`, `ai_agent_state`, `changed` (what actually changed) and `warnings` (for example an AI Agent still assigned to a thread a human now owns). Assigning fires the `conversation.assigned` webhook, so a connected CRM sees the handover.

Deals track a specific unit or product on the pipeline board (see `deelflows-contacts-pipeline`):

```json
deal_create {"subscriber_id": "<subscriber_id>", "stage": "Consultation Booked", "title": "Marina Residences 2BR", "notes": "Budget EUR 300-400k, payment plan"}
deal_move_stage {"deal_id": "<deal_id>", "stage": "Viewing"}
```

## Tags, properties and opt-outs

```json
subscriber_upsert {"subscribers": [{"phone": "+971501234567", "add_tags": ["hot-lead", "investor"], "remove_tags": ["cold"]}]}
subscriber_upsert {"subscribers": [{"phone": "+971501234567", "opted_out": true}]}
```

Tags live on the contact (`conversation_get` shows them). Use existing tag names from `workspace_get`; propose new ones to the Operator instead of inventing near-duplicates ("cyprus", "Cyprus", "CY"). `phone` is the full E.164 number from `subscriber_get`, never the last 4 digits. If the change could trigger a running Journey or Broadcast, nothing is saved: you get `WouldReachSubscribers` or a `confirmation` preview; show it and call `subscriber_apply` only after the Operator approves.

## Internal notes and @mentions

```json
conversation_note_add {"conversation_id": "<conversation_id>", "text": "HANDOFF - wants a call\nWants: 2BR Limassol, investment\nBudget: EUR 300-400k | Timeline: < 3 months | Financing: payment plan\nPromised: brochure sent, Zoom Thu 18:00 Dubai\nNext: confirm the slot", "mention_operator_ids": ["<operator_id>"]}
```

Notes are never sent to the customer; at most 2000 characters, written in the connected Operator's name. `mention_operator_ids` (from `conversation_team_list`, up to 10) gives each teammate an unread mention badge on the thread; mentioning does not assign, so pair it with `conversation_update` for a handoff.
