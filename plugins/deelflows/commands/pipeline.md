---
description: Set up or review the DeelFlows CRM layer, which covers Contact fields, pipeline stages and Deals. Includes stuck-deal reviews and vertical-specific stage sets (real estate, clinics, restaurants, B2B ecommerce).
argument-hint: "<task, e.g. 'set up a pre-sale real-estate pipeline' or 'which deals are stuck in Reservation?'>"
---

Use the **deelflows-contacts-pipeline** skill for: $ARGUMENTS

1. Read first: `pipeline_stages_get`, `workspace_get`, and `deal_list` per stage (follow `next_cursor`) or `subscriber_search` / `subscriber_get` for one Contact.
2. Board review: totals per stage, Deals idle longer than the stage's dwell time (from `updated_at`), one next action per stuck Deal.
3. Changes: propose them as a table and wait for a yes.
   - Stages: `pipeline_stages_set` with the full ordered list, ending in `Won` and `Lost`. It cannot rename, and it can't drop a stage that still holds Deals.
   - Deals: `deal_create`, `deal_update`, `deal_move_stage`. Moves into or out of Won are done by the Operator in the dashboard.
   - Contact fields: `user_property_create`, where type and options are permanent. Values go in with `subscriber_upsert`; if that returns a confirmation, pass it to `subscriber_apply`.
4. Read back after each write and summarise what changed.
5. Opt-in can't be set from here: explain how Contacts opt in, if that's what is being asked.

Before any tool call that sends, submits, publishes, imports, deletes, changes webhooks, or changes a live AI Agent, show what will happen and wait for the user's explicit yes.
