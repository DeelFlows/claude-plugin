---
description: Create, translate or fix a Meta-ready WhatsApp template in DeelFlows (category, named merge tags, text/image/video/PDF header, buttons, Call on WhatsApp, carousels, Product cards, language variants), preview it, save it as a draft, and submit only after approval.
argument-hint: "<need, e.g. 'webinar reminder 1h before, en + ar' or 'fix the rejected presale_launch_en'>"
---

Use the **deelflows-template-studio** skill for: $ARGUMENTS

1. **Brief.** Infer the action, how it will be sent (Journey after an event, Broadcast, Inbox), offer and deadline, languages, media and link. Ask at most 3 short questions, in one message, only for what is missing.
2. **Workspace.** Call `workspace_get` and `template_list` with `search` set to the purpose, to reuse instead of duplicating. To fix a template, read it with `template_list` (`template_id`) and start from its `rejection_reason`. Only if needed: `event_list`, `catalog_list` + `product_list`, `flow_list`.
3. **Draft.** UTILITY only for a non-promotional message about one specific booking, order or registration; otherwise MARKETING. Use the simplest format, and one reusable media template (the file changes per send) rather than one per project. Write each language natively with named `{{tags}}` that exist, and run the skill's self-check (lengths, tag placement, buttons, a working STOP exit, permanent media links).
4. **Preview.** Show a WhatsApp-style mock-up per language: header, body with samples, footer, buttons, category with its reason, tag → data mapping, and one alternative first line. Adjust with the Operator.
5. **Save.** `template_save_draft` once per language, with realistic `variable_examples` and one shared `template_group_key`. If `saved` is false, fix every issue (media issues mean a bad link) and save again; then handle `warnings`.
6. **Submit.** Only after explicit approval of every variant, and after explaining the 5-per-day budget (only submissions Meta receives count), call `template_submit` with the save's `confirmation_id`, its `name` as `template_name`, and `language` and `body` unchanged. Then check `template_list` (`template_id`) for Approved or `rejection_reason`, and say which Journey step or Broadcast will send it.

Before any tool call that sends, submits, publishes, imports, deletes, changes webhooks, or changes a live AI Agent, show what will happen and wait for the user's explicit yes.
