# Inbox triage playbook

Distilled from Meta's WhatsApp pricing and policy docs, Intercom Fin, Front, respond.io, Zendesk intelligent triage, SleekFlow / Wati / Gallabox real-estate flows, speed-to-lead studies (InsideSales / MIT) and Anthropic's ticket-routing guide.

## 1. The window comes first

| State (from `conversation_list` / `conversation_get`)   | What can be sent                               | Cost to the business                                                                                      |
| ------------------------------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `session_window_open: true`                             | Free-form text reply, or any Approved template | Free-form is free. A UTILITY template is free inside the window.                                          |
| `session_window_open: false`                            | Approved template only                         | Charged per delivered template at its category's rate                                                     |
| `free_ad_window_open: true` (Click-to-WhatsApp ad lead) | As above, depending on the session window      | Every message is free until `free_ad_window_expires_at` (Meta's 72 hours from the business's first reply) |

- `awaiting_reply` + buying intent + `session_window_minutes_left < 120` = **last chance**: reply now or lose free-form for this lead.
- When **we** sent the last message and the window closes soon, a reply that ends with an easy question ("Morning or afternoon for the call?") legitimately invites the customer to reopen it.
- Each customer message resets the 24 hours; a template does not.
- `conversation_draft_template_reply` returns `meta_charge` and `cost_note`; read them out before a "send". Meta changes rates on quarter starts, so never promise a price, only the category.

## 2. Signals DeelFlows already computes

- `intent`: `buying`, `pricing`, `support`, `complaint`, `spam`, `other`.
- `sentiment`: `positive`, `neutral`, `negative` (no "angry" label: use `negative`, or `intent: "complaint"`).
- `lead_score`: 0-100, null when unscored.
- `awaiting_reply`: the customer wrote last.
- `ai_agent_state`: `answering`, `stopped` (taken over or escalated, with `ai_agent_stopped_at`), `none`.
- `untrusted_summary`: rolling AI summary (300 characters in the list, longer in `conversation_get`). Triage from it first.

Keep this taxonomy. Put vertical detail in tags (`interest:off-plan`, `webinar-registered`) and pipeline stages, not new labels.

## 3. Priority rubric (urgency is business impact and time, not tone)

| Priority | Any of these                                                                                                                                                                                                                    | First response                                                                                          |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| P0       | `awaiting_reply` with `buying`/`pricing` and `session_window_minutes_left < 120`; `complaint` or `negative` from a customer or open deal; payment, refund or legal issue; `ai_agent_state: "stopped"` with the customer waiting | Now, by a human                                                                                         |
| P1       | New lead with `buying` or `pricing`; `lead_score >= 70`; reply to a campaign or template; a webinar or consultant call today; `unread_mention_count > 0`                                                                        | Within 5 minutes (speed to lead: contact within 5 minutes vs 30 is roughly 100x more likely to connect) |
| P2       | Follow-up answerable from the thread; `pending_suggestion_count > 0` on a calm thread                                                                                                                                           | Within 1 hour                                                                                           |
| P3       | Thanks / ok / emoji only, spam, off-topic                                                                                                                                                                                       | Close, mark read, or batch                                                                              |

A calm "I'm ready to pay the reservation fee today" outranks an angry "your bot is slow". When unsure between two levels, pick the higher one and show the reason as a chip ("window 38m", "asked payment plan", "AI handed over", "VIP budget").

Default SLA targets to quote (configurable per business): new lead / buying signal ≤ 5 min; existing customer ≤ 15 min; complaint ≤ 15 min by a human; after hours, an honest "a consultant replies at 09:00 Limassol time" instead of "right away".

## 4. Who is answering? (agent collision)

Read `assigned_operator` and `ai_agent_state` before any reply, and read the draft's `warnings` out loud.

| State                                                            | Before you reply                                                                                                                                                                                       |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ai_agent_state: "answering"`, Operator replies by hand          | `conversation_update {"conversation_id": "<conversation_id>", "assigned_operator": "me", "assigned_agent_id": null}` first                                                                             |
| `ai_agent_state: "none"` and the Workspace has a Live agent      | Same call: `null` is remembered and stops the default agent claiming the thread on the next customer message                                                                                           |
| `ai_agent_state: "answering"` and `pending_suggestion_count > 0` | The agent is in suggest mode: approve or dismiss its suggestion instead of writing a third message                                                                                                     |
| `ai_agent_state: "stopped"`                                      | The agent stays silent. If it escalated, the customer was told a person is coming: answer within the P0 SLA and do not re-ask what the summary already holds                                           |
| `assigned_operator: "someone_else"`                              | Do not reply over a teammate. Propose a note with `mention_operator_ids`, or ask the Operator; reassign only with `take_from_teammate: true`                                                           |
| Handing back to the AI                                           | `conversation_update {"conversation_id": "<conversation_id>", "assigned_agent_id": "<agent_id>", "assigned_operator": "unassigned"}` (a Live agent from `agent_list`) plus a note with what was agreed |

`agent_get {"agent_id": "<agent_id>"}` shows the agent's `autonomy` (SuggestOnly, AutoReplyWithEscalation, AutoReplyFull) when you need to explain why it did or did not reply. Questions the agent escalated because it lacked an answer are knowledge gaps: offer to add them with `deelflows-ai-agent-architect`.

## 5. Stage moves

1. `pipeline_stages_get` once per session; use only those names (a real-estate Workspace might have New Lead, Webinar Registered, Webinar Attended, Consultation Booked, Viewing, Reservation, Won, Lost; a clinic: Enquiry, Booked, Attended, Follow-up).
2. Lightweight: `conversation_update {"conversation_id": "<conversation_id>", "pipeline_stage": "Consultation Booked"}`.
3. To track a specific unit or product: `deal_create {"subscriber_id": "<subscriber_id>", "stage": "Consultation Booked", "title": "Marina Residences 2BR"}`, then `deal_move_stage {"deal_id": "<deal_id>", "stage": "Viewing"}`.
4. Won records a sale and drives revenue attribution. Neither tool moves into or out of Won; when a reservation or payment is confirmed, tell the Operator to mark it sold in the dashboard.

## 6. Vertical signals worth a higher priority

- **Real estate (pre-sale / off-plan, international buyers):** payment plan, floor plan, price list, "still available?", a viewing or Zoom, a budget, timeline < 3 months, cash; came from a launch ad or webinar. Escalate legal, tax, Golden Visa / residency outcomes and guaranteed-return questions to a consultant.
- **Ecommerce:** order status, wrong item, delivery delay (complaint risk), cart questions with a coupon, size or stock. Order facts come from the store integration or the Operator, never from memory.
- **Clinics:** appointment changes, results, pain or urgency words. Never give medical advice in chat; book or hand off. Keep diagnoses out of messages (lock-screen privacy).
- **Restaurants:** same-day reservations, party size, allergies, delivery complaints.
- **Agencies (B2B):** package questions, start date, decision maker, monthly volume.

## 7. Language

Detect per message and mirror the customer's language and script; Arabizi (Arabic in Latin letters with 2/3/5/7) counts as Arabic-speaking. Summaries, notes and the triage table go in the Operator's language. If one language has no teammate, say so in the table so the Operator can route it.

## 8. Bulk triage pattern

1. One `conversation_list` call per queue (last chance → answer now → pick-up).
2. Table + numbered action menu (SKILL.md step 3).
3. The Operator answers in one line ("reply 1,3; template 2; take 4; hand 5 to Andreas; close 6").
4. Draft all approved replies, show them together with phone digits and warnings; send only those confirmed.
5. Apply routing, notes and `conversation_mark_read`; re-list the queue to verify; summarise: sent, changed, still needs a human.
