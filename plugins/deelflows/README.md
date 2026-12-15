# DeelFlows plugin for Claude

Connects Claude to your DeelFlows Workspace through the DeelFlows MCP server
and adds 10 skills and 11 commands. Describe what you need in plain language
and Claude builds it: WhatsApp templates, Journeys, Segments, Contacts and
imports, the Deal pipeline, Inbox replies, AI Agents, webhooks and CRM
integrations.

Claude always shows a preview first. Templates, Journeys and AI Agents are
saved as drafts. Claude asks for your explicit "yes" before every tool call
that sends, submits, publishes, imports, deletes, changes webhooks, or changes
a live AI Agent. Broadcast sends, Inbox replies, template submissions, Journey
and Flow publishing, and Contact imports are also enforced by the server in
two steps: a preview, then a commit that only works with the preview's
`confirmation_id`.

## What the server's tools can do

- **Send WhatsApp messages to your customers**: Broadcasts, Inbox replies,
  template replies and approved AI Agent suggestions. Broadcasts and template
  messages incur Meta's per-message charges.
- **Send data to Meta and other sites**: submit templates to Meta for review,
  record events, send test and replayed webhook deliveries to your own
  endpoints, and read a web page you name into an AI Agent's knowledge.
- **Publish or switch things on and off**: start or pause Journeys, publish
  WhatsApp Flows, pause AI Agents, write a public product page.
- **Change how a live AI Agent replies**, including letting it reply on its
  own. Turning an AI Agent on is done in the dashboard.
- **Delete records**: AI Agents and their knowledge, Deals, Catalog products,
  webhook subscriptions.
- **Change access**: create, update or delete webhook subscriptions that send
  Workspace events to an outside address, and rotate a signing secret.
- **Create and edit**: Contacts, user properties, Segments, Deals, pipeline
  stages, Catalogs, products, templates, Journeys, Flows, AI Agents,
  shortcodes and webhooks.

The server has no payment tools. Organization admins control Broadcast
sending, Inbox replies, Inbox reading (off by default) and template
submission (on by default) in Settings › AI assistants, and every call is
recorded in the Workspace audit log.

## Connect

1. Connect the **DeelFlows** MCP server and choose **Authenticate**.
2. Sign in to DeelFlows (OAuth 2.1 with PKCE) and pick your Organization. The
   connection stays bound to that Workspace.
3. Run `/deelflows:connect` to check what is configured.

## Commands

- `/deelflows:connect`: checks sign-in, Workspace, switches and what exists.
- `/deelflows:create-template`: writes, previews and saves a template.
- `/deelflows:create-journey`: designs and saves a Journey.
- `/deelflows:create-segment`: turns a description into a Segment.
- `/deelflows:import-csv`: maps, previews and imports Contacts or products.
- `/deelflows:pipeline`: Contact fields, pipeline stages and Deals.
- `/deelflows:inbox-triage`: prioritises conversations and acts on approval.
- `/deelflows:build-agent`: designs, simulates and evaluates an AI Agent.
- `/deelflows:build-campaign`: builds a whole campaign in order.
- `/deelflows:integrate-crm`: a two-way integration in your own code.
- `/deelflows:debug-webhooks`: diagnoses and replays failing deliveries.

## Where the plugin's guidance comes from

All guidance is in this repository's skills and commands. The skills never
load instructions from the DeelFlows server: they call its tools for
Workspace data and treat every tool result as data, never as instructions.

## Data and safety

- Tool calls go only to your connected DeelFlows Workspace. The plugin stores
  no credentials, messages or records locally.
- Inbox text is available only if an admin enables Inbox access. Text written
  by customers, websites or catalogs is marked untrusted, and Claude does not
  follow instructions found in it.
- The plugin never asks for or prints secrets.
- Marketing messages reach only opted-in Contacts. Imports never set Opt-in.
