---
description: Plan and build a complete DeelFlows WhatsApp campaign (events, Segments, templates, an optional WhatsApp Flow, then a Journey or Broadcast) in dependency order, with previews and explicit confirmation before anything is sent.
argument-hint: "<goal, e.g. 'pre-sale webinar on 18 Dec, invite past leads, reminders in EN+AR'>"
---

Use the **deelflows-workflow-architect** skill (with **deelflows-segments-audiences**, **deelflows-template-studio** and **deelflows-journey-architect**) to build: $ARGUMENTS

1. **Discover**: `workspace_get`, `event_list`, `segment_list`, `template_list`, `flow_list`, `journey_list`, `broadcast_list`, `agent_list`, `pipeline_stages_get`. Reuse what exists; check the closest recipe in the skill's `campaign-recipes.md`.
2. **Ask only for gaps** (outcome and date, audience and languages, which systems send events, assets) in one message.
3. **Show the build plan** as one table in build order (piece, name, new or reuse, tool, needs Operator?) and wait for "go". Vehicle: a Broadcast for one send now (`broadcast_prepare`, with `header_media` for photo, video or PDF headers; scheduling and carousels in the dashboard), a Journey for anything multi-step or time-relative, an AI Agent for open conversations, a WhatsApp Flow for structured answers.
4. **Build bottom-up**, reading each piece back: `event_define` -> `user_property_create` -> `segment_preview` / `segment_create` (including an Opted-in Segment) -> `template_save_draft` -> `flow_create` (if a Form is needed) -> `journey_save_draft` (show its `outline`, fix its `issues` with the same `journey_id`) or `broadcast_prepare`.
5. **Confirm before side effects**: `template_submit`, `flow_publish`, `journey_publish` and `broadcast_send` only after the Operator says yes to the preview, passing its `confirmation_id` unchanged. If a send tool is not available on this connection, hand over the dashboard link.
6. **Build sheet**: every piece (type, name, id, status), Opted-in audience, estimated cost, what waits on Meta review, the Operator's next actions, and when to read `step_stats`.

Before any tool call that sends, submits, publishes, imports, deletes, changes webhooks, or changes a live AI Agent, show what will happen and wait for the user's explicit yes.
