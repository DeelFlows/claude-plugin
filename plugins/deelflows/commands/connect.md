---
description: Check the DeelFlows connection (sign-in, Workspace, access mode and send switches, WhatsApp number, connected stores) and take stock of templates, Segments, Journeys, Flows, AI Agents, pipeline, webhooks and catalogs, then suggest next steps.
---

Check the DeelFlows connection and give a short status report. Read-only: create or change nothing.

1. **Sign-in.** Call the `workspace_get` MCP tool.
   - If the DeelFlows server isn't connected or asks for sign-in, tell the user to authenticate the **deelflows** MCP connector (in Claude Code, run `/mcp`, pick **deelflows** and finish the browser OAuth sign-in). In that flow they choose the Organization, which fixes the Workspace for this connection.
   - For headless use (CI, servers), point them to https://www.deelflows.com/docs/integrations/ai-assistants for API-key setup. An API key reads and saves drafts only: it cannot send, submit, publish or import, and it has no Inbox access. Those need an Operator signed in.
2. **Workspace and access.** From `workspace_get`: the Workspace name and plan, and `assistant_access`: whether it is on, the access mode (Read or Write), and the switches for Inbox read, Inbox reply, Broadcast send, template submission and Journey entry writes. If something the user will need is off, quote `how_to_change`.
3. **WhatsApp and stores.** Whether a WhatsApp number is connected (display number and business name) and whether `sends_blocked_by_meta_billing` is set; that blocks every send. List connected stores (Shopify, WooCommerce, Salla) if any.
4. **Inventory** (skip a call that is refused for access or plan, and say so):
   - templates by status (`template_list`), Segments (`segment_list`), Journeys (`journey_list`), WhatsApp Flows (`flow_list`), pipeline stages (`pipeline_stages_get`), AI Agents with their status (`agent_list`);
   - webhook subscriptions (`webhook_list`): URL host, event count, enabled;
   - catalogs with their type and product counts (`catalog_list`);
   - Inbox: open conversations waiting for a reply (`conversation_list`), only when Inbox read is on.
   - Counts of user properties and tags come from `workspace_get`.

Output a compact readiness checklist with `[OK]`, `[WARN]` and `[OFF]` markers, then 3 concrete next commands that fit what is missing or ready, for example `/deelflows:create-template`, `/deelflows:create-segment`, `/deelflows:create-journey`, `/deelflows:build-agent`, `/deelflows:inbox-triage`, `/deelflows:import-csv`, `/deelflows:build-campaign`. Never print tokens or secrets.
