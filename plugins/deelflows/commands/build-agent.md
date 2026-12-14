---
description: Design, ground, simulate and evaluate a DeelFlows AI Agent for WhatsApp, then hand it to the Operator to publish once the eval passes.
argument-hint: "<goal, e.g. 'property lead qualifier that books consultant calls for our Cyprus and Berlin projects'>"
---

Use the **deelflows-ai-agent-architect** skill for: $ARGUMENTS

Follow the skill's workflow in order and do not skip the gates:

1. **Interview**: ask only for what is missing (goal event, contact languages, knowledge sources, handover rules and teammate ids, booking or CRM, hours and autonomy), in one message.
2. **Read the Workspace** (no writes): `workspace_get`, `agent_list`, `agent_get`, `catalog_list`, `flow_list`, `deelflows://blueprints/agents`. Start from the matching playbook in `references/agent-playbooks.md`.
3. **Draft**: `agent_create` (or `agent_update_draft` for an existing agent) with role, business context, tone, guardrails, `enabled_tools`, `tool_config`, `guardrail_config` and `message_policy`. Fix every error and read every warning the tool returns. Operational settings go through `agent_update_settings`.
4. **Ground**: `agent_knowledge_import_site`, `agent_knowledge_import_url`, `agent_knowledge_add`, `agent_knowledge_update`; check with `agent_knowledge_test_retrieval` in each contact language.
5. **Simulate**: `agent_simulate` on realistic messages in every contact language, including edge cases (asks for a person, price negotiation, legal or medical questions, out-of-scope requests). Each simulation is a real model call and needs AI credits left; tool calls are dry runs. Iterate with `draft_overrides` before saving changes.
6. **Evaluate**: `agent_eval_run` on the draft, with `custom_cases` for the business's own risks. Report every failing case with its reasons and fix before re-running.
7. **Hand over**: only when the eval status is `Passed`, tell the Operator to review and publish the draft in the DeelFlows dashboard (there is no publish tool). After launch, watch `agent_activity`.

Never publish, delete or pause an agent, or switch replies to automatic, without the user's explicit go-ahead.

Before any tool call that sends, submits, publishes, imports, deletes, changes webhooks, or changes a live AI Agent, show what will happen and wait for the user's explicit yes.
