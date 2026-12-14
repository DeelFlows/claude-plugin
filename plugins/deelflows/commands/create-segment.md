---
description: Build, preview and save a DeelFlows audience Segment from a plain-language description, with the size and Opt-in split shown before anything is saved.
argument-hint: "<audience, e.g. 'opted-in investors in Cyprus or Greece who attended the webinar but have not booked a call'>"
---

Use the **deelflows-segments-audiences** skill for: $ARGUMENTS

1. Restate the audience in one line; ask only about real ambiguity (which countries, how many days, marketing or service).
2. Read `segment_list` (reuse a match), `workspace_get` (property types and options), `event_list`, and `template_list` only for template-specific rules.
3. Draft the spec from `references/segment-spec.md` / `segment-recipes.md`: `opted_in` for marketing, `countries` for several countries, one `group` with `match: "any"` for OR logic, `count` exactly 0 for "never did". Show it as a condition → reason table. If data is missing, propose the property or event and how it gets filled.
4. Validate names, operators and option spellings, then `segment_preview { "match", "conditions" }` and poll `segment_preview { "preview_id" }` until `status: "ready"`.
5. Sanity-check (0 results, suspiciously large, mostly Not opted in) and fix by re-previewing.
6. Show size, Opted in / Not opted in, up to 5 masked samples and a proposed name. After a yes, `segment_create { "preview_id", "name", "description" }`, then `segment_list { "segment_id" }` to confirm.
7. Suggest the Broadcast or Journey that should use it.

Before any tool call that sends, submits, publishes, imports, deletes, changes webhooks, or changes a live AI Agent, show what will happen and wait for the user's explicit yes.
