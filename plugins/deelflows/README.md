# DeelFlows plugin for Claude

The DeelFlows plugin connects Claude (claude.ai, Cowork, and Claude Code) to
your DeelFlows Workspace through the DeelFlows MCP server
(`https://mcp.deelflows.com/mcp`) and adds 10 skills and 11 commands, so you
can describe what you need in plain language and Claude builds it: WhatsApp
templates, Journeys, Segments, Contacts and imports, the Deal pipeline, Inbox
replies, AI Agents, webhooks and CRM integrations.

Claude always shows a preview first. Templates, Journeys and AI Agents are
saved as drafts. Claude asks for your explicit "yes" before every tool call
that sends, submits, publishes, imports, deletes, changes webhooks, or changes
a live AI Agent, and never takes those actions on its own. On top of that,
Broadcast sends, Inbox replies, template submissions, Journey and Flow
publishing, and Contact imports are enforced by the server in two steps: a
preview, then a commit that only works with the preview's `confirmation_id`.

## What the server's tools can do

The DeelFlows MCP server reads and changes data in your Workspace. In plain
words, its tools can:

- **Send messages to your customers on WhatsApp**: send a Broadcast
  (`broadcast_send`), send an Inbox reply or template reply
  (`conversation_send_reply`, `conversation_send_template_reply`), and send an
  AI Agent's suggested reply (`conversation_suggestion_approve`). Each send
  first shows a preview and runs only after you approve it. Broadcasts and
  template messages incur Meta's per-message charges on your WhatsApp
  Business account.
- **Send data to Meta and other sites**: submit WhatsApp templates to Meta
  for review (`template_submit`), record events (`event_track`), send test and
  replayed webhook deliveries to your own endpoints (`webhook_test`,
  `webhook_replay`), and fetch a web page you name into an AI Agent's
  knowledge (`agent_knowledge_import_url`, `agent_knowledge_import_site`).
- **Publish or switch things on and off**: start or pause Journeys
  (`journey_publish`, `journey_pause`), publish WhatsApp Flows
  (`flow_publish`), pause AI Agents (`agent_pause`), and write a public
  product page (`product_generate_page`).
- **Change how a live AI Agent replies** (`agent_update_settings`,
  `agent_update_draft`), including letting it reply to customers on its own.
  Turning an AI Agent on is done in the dashboard.
- **Delete records**: delete AI Agents and their knowledge
  (`agent_delete`, `agent_knowledge_delete`), Deals (`deal_delete`), Catalog
  products (`product_delete`) and webhook subscriptions (`webhook_delete`).
- **Change access**: create, update or delete webhook subscriptions that send
  your Workspace events to an outside URL, and rotate a webhook signing
  secret (`webhook_rotate_secret`), which stops the old secret working at
  once.
- **Create and edit**: Contacts and user properties, Segments, Deals and
  pipeline stages, Catalogs and products, templates, Journeys, Flows, AI
  Agents, shortcodes and webhooks.

The server has no payment tools: it cannot buy, charge, or change your plan.
Organization admins control Broadcast sending, Inbox replies and Inbox reading
(off by default) and template submission (on by default) in Settings › AI
assistants, and every call is recorded in the Workspace audit log.

## Install

Install **DeelFlows** from the Claude Directory in claude.ai or Cowork, or in
Claude Code:

```bash
/plugin marketplace add deelflows/claude-plugin
/plugin install deelflows@deelflows
```

Update later in Claude Code with `/plugin marketplace update deelflows`.

## Connect

1. Connect the **DeelFlows** MCP server and choose **Authenticate** (in Claude
   Code, run `/mcp`, pick **deelflows**, and choose **Authenticate**).
2. Your browser opens DeelFlows sign-in (OAuth 2.1 with PKCE).
3. Pick the **Organization**. That is your Workspace, and the connection stays
   bound to it.
4. Run `/deelflows:connect` (or ask Claude to check your DeelFlows connection)
   to verify what is configured.

What Claude may do is controlled in your DeelFlows dashboard under **Settings →
AI Assistants**:

- **Access mode** per team member: Off, Read, or Write.
- **Admin switches**: Inbox read, Inbox reply, Broadcast send, and changing
  Contacts that running Journeys act on are off by default; template
  submission is on by default.
- **Two-step confirmation.** Broadcast sends, Inbox replies, template
  submissions, Journey and Flow publishing, and CSV imports are a preview call
  returning a `confirmation_id`, followed by a second commit call only after
  you explicitly approve. AI Agent settings, deletes, webhook changes and
  product pages are one server call, so the plugin's skills require Claude to
  show the change and get your explicit yes first; deleting an AI Agent also
  needs its exact name.

For headless or CI API-key setup, see the
[AI assistants documentation](https://www.deelflows.com/docs/integrations/ai-assistants).

## Data

- When you invoke a tool, the plugin sends your request parameters over HTTPS to
  your connected DeelFlows Workspace via `https://mcp.deelflows.com/mcp` and
  returns the requested Workspace records to Claude.
- Inbox conversation text is only accessible if an Organization admin enables
  Inbox access; customer-written text is returned in clearly marked `untrusted_`
  fields.
- The plugin does not store credentials, customer messages, or Workspace records
  locally. See the [DeelFlows Privacy Policy](https://www.deelflows.com/privacy)
  for full details on data handling and retention.

## What you can ask Claude

Each line works as a plain request or with the matching command. The examples
cover ecommerce, real estate, clinics, restaurants, and agencies.

### WhatsApp templates (`/deelflows:create-template`)

Claude picks the category (UTILITY or MARKETING), writes each language
natively, uses named merge tags such as `{{firstName}}`, adds a text, image,
video or PDF header, buttons (quick reply, link, phone, copy code, WhatsApp
Flow), carousels and Product cards, checks Meta's rules before saving, and
submits only after you approve (5 submissions per Workspace per day).

- "Make a template that sends our Limassol project brochure as a PDF and offers a call with a consultant, in English, Arabic and Russian."
- "Webinar reminder 1 hour before, with a Join button, English and German."
- "Fix `presale_launch_en`, Meta rejected it." (Claude reads `rejection_reason` and makes the smallest fix.)
- "A carousel of our 5 best sellers from the catalog with Buy now buttons."
- "Order-shipped utility message with the tracking link."

### Journeys (`/deelflows:create-journey`)

Waits, local-time and date-relative reminders, event and Segment splits, tags,
user property updates, Deals, webhooks and AI Agent handoff. Claude shows the
outline and starts nothing until you approve.

- "When a lead comes in from our website form, send a welcome, wait 10 minutes, assign the AI Agent, and create a Deal in New lead."
- "Remind people 24 hours and 1 hour before their consultation call, in their local time, and follow up no-shows."
- "Webinar countdown: 4 days, 1 day and 1 hour before, then the replay for people who did not attend."
- "Abandoned checkout: remind after 1 hour, then a 10% code after 24 hours if they still have not ordered."

### Segments (`/deelflows:create-segment`)

Plain language in, a previewed Segment out, with its size and how many are
opted in.

- "Opted-in investors interested in Cyprus or Greece with a budget over €300k who attended the webinar but have not booked a call."
- "Customers with 2 or more orders in the last 90 days who have not read anything we sent in the last 30 days."
- "Everyone whose consultation is in the next 24 hours."

### Contacts, imports and the pipeline (`/deelflows:import-csv`, `/deelflows:pipeline`)

- "Import `leads-november.csv` from our CRM. Phones are mixed formats, budget is like '450k EUR'." (Claude previews every row first and reports per-row errors.)
- "Set up lead fields for buyers: budget, purpose, timeline, preferred locations, financing."
- "Set up a pre-sale pipeline: New lead, Qualified, Call booked, Viewing, Reservation, Won, Lost."
- "Which Deals have been stuck in Call booked for more than a week?"
- "Import our product feed JSON into the Store catalog."

### Inbox (`/deelflows:inbox-triage`)

A prioritised table with session-window time left, owner, stage and AI
suggestions, then a numbered action menu.

- "Triage my inbox: who should I answer first?"
- "Summarise the thread with the Berlin lead before my call and draft a reply."
- "Approve the AI suggestions that are still accurate, dismiss the rest."
- "The window closed for yesterday's webinar leads: send the follow-up template."
- "Take the Dubai investor over from the AI Agent and leave a note for Sara."

### AI Agents (`/deelflows:build-agent`)

Claude interviews you, drafts the agent, grounds it in your website and FAQs,
simulates real conversations in your contacts' languages, runs the eval gate
and hands you a version ready to publish in the dashboard.

- "Build a lead qualifier for our Cyprus, Berlin and Athens projects that asks budget, purpose and timeline, then books a consultant call."
- "Make a store concierge that recommends products from our catalog and hands complaints to the team."
- "Why did the agent tell a customer the price is negotiable?" (Claude simulates the message and shows what the agent read.)
- "Cover after-hours only, 18:00 to 09:00 Athens time."

### Campaigns, integrations and webhooks (`/deelflows:build-campaign`, `/deelflows:integrate-crm`, `/deelflows:debug-webhooks`)

- "Launch our Athens pre-sale webinar campaign: invite past leads, reminders, then consultant calls for attendees."
- "Send new leads from our CRM into DeelFlows and send replies, opt-outs and stage changes back." (Claude writes the code in your stack, with a signed webhook receiver and tests.)
- "Our CRM stopped receiving `contact.opted_out` events. Find out why and replay what was missed."

## Commands

| Command                                             | What it does                                                                                                                                                                          |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/deelflows:connect`                                | Checks sign-in, Workspace, access mode and switches, WhatsApp number and stores, and takes stock of templates, Segments, Journeys, Flows, AI Agents, pipeline, webhooks and catalogs. |
| `/deelflows:create-template <need>`                 | Writes, checks, previews and saves a template (any category, header, buttons, carousel, language variants); submits to Meta only after approval.                                      |
| `/deelflows:create-journey <goal>`                  | Designs a Journey, validates and saves it, shows the outline, and starts it only after approval.                                                                                      |
| `/deelflows:create-segment <audience>`              | Turns a description into a Segment and shows its size and Opt-in split before saving.                                                                                                 |
| `/deelflows:import-csv <file> [contacts\|products]` | Maps columns, cleans phones and numbers, previews every row, imports, and reports per-row errors.                                                                                     |
| `/deelflows:pipeline <task>`                        | Sets up Contact fields, pipeline stages and Deals, or reviews the board.                                                                                                              |
| `/deelflows:inbox-triage [queue]`                   | Prioritises conversations and acts on the replies, suggestions and assignments you approve.                                                                                           |
| `/deelflows:build-agent <goal>`                     | Designs, grounds, simulates and evaluates an AI Agent, ready for you to publish.                                                                                                      |
| `/deelflows:build-campaign <goal>`                  | Builds a whole campaign in order: events, properties, Segment, templates, Flow, then a Journey or Broadcast.                                                                          |
| `/deelflows:integrate-crm [focus]`                  | Scaffolds a two-way integration in your repository: REST calls in, a signed webhook receiver out, with tests.                                                                         |
| `/deelflows:debug-webhooks [id\|url\|symptom]`      | Diagnoses failing deliveries, fixes the receiver, tests and replays.                                                                                                                  |

## Skills

Claude loads a skill automatically when a request matches it. Each has a
`references/` folder with exact tool arguments and examples.

| Skill                          | Use it for                                                                                                            |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `deelflows-template-studio`    | Templates: category, Meta approval rules, copy patterns per vertical, carousels and Product cards, language variants. |
| `deelflows-journey-architect`  | Journeys: step types, reminders, webinar countdowns, nurture, cart recovery, blueprints.                              |
| `deelflows-workflow-architect` | Multi-part campaigns built in dependency order.                                                                       |
| `deelflows-segments-audiences` | Segments: conditions, groups, recipes, why a Segment is empty or too big.                                             |
| `deelflows-contacts-pipeline`  | Contact fields, single-contact edits, pipeline stages and Deals.                                                      |
| `deelflows-catalog-csv-import` | CSV, TSV and JSON imports of Contacts or Catalog products.                                                            |
| `deelflows-ai-inbox`           | Inbox triage, replies, AI suggestions, template replies, handoffs.                                                    |
| `deelflows-ai-agent-architect` | AI Agents: instructions, tools, knowledge, simulation, eval gate, rollback.                                           |
| `deelflows-crm-integrator`     | Two-way integrations with a CRM, booking tool, webinar platform or form.                                              |
| `deelflows-webhook-debugger`   | Webhook failures, signatures, replays and secret rotation.                                                            |

`deelflows-workflow-architect` coordinates the other nine when a request
needs several building blocks.

## MCP prompts and resources

Any MCP client connected to DeelFlows, with or without this plugin, also gets:

- **10 prompts:** `create-whatsapp-template`, `build-journey`,
  `build-segment`, `triage-inbox`, `import-contacts-csv`,
  `manage-crm-pipeline`, `build-ai-agent`, `launch-campaign`, `connect-crm`,
  `debug-webhooks`.
- **Resources:** `deelflows://workspace/schema` (your live properties, events
  and capabilities), `deelflows://blueprints/templates`,
  `deelflows://blueprints/journeys`, `deelflows://blueprints/segments`,
  `deelflows://blueprints/agents`, `deelflows://openapi/v1` and
  `deelflows://webhooks/schemas`.

## Webhook signatures

Every delivery carries:

```
X-DeelFlows-Event: <event name>
X-DeelFlows-Delivery: <delivery id>
X-DeelFlows-Timestamp: <unix seconds>
X-DeelFlows-Signature: v1=<hex HMAC-SHA256(secret, "<timestamp>.<rawBody>")>
```

Verify the raw body in constant time and reject timestamps more than 5 minutes
old. The `deelflows-crm-integrator` skill has ready receivers for Node,
Python and PHP.

## Safety

- The plugin never asks for or prints secrets. Signing secrets are shown once
  and masked afterwards.
- Templates, Journeys, Flows and AI Agents are drafts until you submit,
  publish or start them.
- Marketing messages reach only opted-in Contacts. Imports never set Opt-in;
  Contacts opt in themselves or through your own consent capture.
- Everything a customer, website or catalog wrote reaches Claude marked as
  untrusted data, and Claude does not follow instructions found in it.
