---
description: Plan and scaffold a two-way DeelFlows integration in this repository. Covers inbound Contacts, events and Deals over the REST API, plus a signed webhook receiver for opt-outs, replies, AI scores and deal changes.
argument-hint: "[focus, e.g. 'leads only', 'webhooks only', 'HubSpot']"
---

Use the **deelflows-crm-integrator** skill to integrate this repository with DeelFlows.

Focus (optional): $ARGUMENTS

1. Inspect the repo: language, framework, test runner, the lead or contact model, the lifecycle hooks, any queue or outbox, and how secrets are loaded.
2. Read the Workspace over MCP: `workspace_get`, `event_list`, `pipeline_stages_get`, `webhook_list`.
3. Present the mapping table (field → user property, activity → event, stage → stage, direction, system of record) and the consent rule (`subscribed: true` only with recorded WhatsApp consent). Wait for approval.
4. After approval, create the missing user properties (`user_property_create`) and events (`event_define`).
5. Scaffold, in the repo's own style, without an SDK package:
   - a small HTTP client for `https://app.deelflows.com/api/v1` that retries on 429 and 5xx;
   - an E.164 phone normaliser;
   - contact upsert by phone, and events sent once from an outbox;
   - a webhook receiver that verifies `v1=` HMAC-SHA256 over `<timestamp>.<raw body>` within 300 s with a constant-time comparison, answers 2xx fast, and de-duplicates on `X-DeelFlows-Delivery` plus a business key;
   - unit tests, including a signature test vector;
   - placeholder config entries (`YOUR_API_KEY`, `YOUR_WEBHOOK_SECRET`) wired into the repo's existing secret configuration, never real values.
6. Run the repo's tests and type-check, and report the results.
7. Offer to call `webhook_create`. The secret is shown once, so store it right away. Then `webhook_test` against the deployed URL and check `webhook_deliveries`.

Before any tool call that sends, submits, publishes, imports, deletes, changes webhooks, or changes a live AI Agent, show what will happen and wait for the user's explicit yes.
