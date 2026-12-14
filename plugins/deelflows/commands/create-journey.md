---
description: Design, validate and save a DeelFlows WhatsApp Journey (reminders, lead follow-up, webinar countdown, nurture, cart recovery, recall) from a goal, then start it only after you approve the preview.
argument-hint: "<goal, e.g. 'consult-call reminders 24h and 1h before, rebook no-shows'>"
---

Use the **deelflows-journey-architect** skill for: $ARGUMENTS

1. **Discover** in parallel: `workspace_get` (user properties), `event_list`, `segment_list`, `template_list`, `pipeline_stages_get`, `agent_list`, `journey_list`. Use the blueprints bundled in the deelflows-journey-architect skill (`references/journey-blueprints.md`). Never invent names or ids.
2. **Ask only what is missing** in one message: goal and window, trigger, who must stop receiving, languages, assets.
3. **Propose** the Journey from the closest blueprint as a timeline table (when, step, template and category, why). Use only the fields in the skill's `step-types-reference.md`: unknown fields are refused.
4. **Pre-flight**: events defined; user properties exist; templates Approved or queued for `template_submit`; named-tag templates without `variables`; `header_media` on every media-header send; every MARKETING send behind the Opt-in Segment; exact stage names; a 300 s `wait` before splits on data written in the run; `if_past: "skip"` waits followed directly by their `send_template`.
5. **Save** with `journey_save_draft`. An error saved nothing: fix the named path and retry. A success saved the draft: show the returned `outline` verbatim, each `issues` entry with its fix, `sends_per_subscriber` and `ready_to_activate`; fix issues by saving again with the same `journey_id`. Read it back with `journey_list`.
6. **Start only after an explicit yes**: `journey_publish` previews audience, Opt-in split, estimated cost and warnings; confirm with the `confirmation_id`. If `journey_publish` is not in the tool list, give the `dashboard_url` so the Operator starts it there.
7. **After a week**: read `step_stats` from `journey_list` and suggest one change.

Before any tool call that sends, submits, publishes, imports, deletes, changes webhooks, or changes a live AI Agent, show what will happen and wait for the user's explicit yes.
