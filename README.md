# DeelFlows MCP server and Claude plugin

[DeelFlows](https://www.deelflows.com) is the WhatsApp agent that knows your
customers: WhatsApp marketing, a shared Inbox, a deal pipeline and AI agents
for online stores and service businesses.

This repository holds the official DeelFlows plugin for Claude and the
listing for the hosted DeelFlows MCP server.

## The DeelFlows MCP server

- **Server URL:** `https://mcp.deelflows.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth with your DeelFlows account; you pick the Workspace the
  connection is for. Headless clients can instead send a DeelFlows API key as
  `Authorization: Bearer <your-api-key>` (API keys can read and save drafts
  only).
- **MCP Registry name:** `io.github.DeelFlows/deelflows`
- **Setup guide:** https://www.deelflows.com/docs/integrations/ai-assistants

Ask in plain language and your assistant builds it: Meta-ready WhatsApp
templates (headers, buttons, carousels, language variants), Segments with a
size preview, Broadcasts, Journeys, Contact imports, the Deal pipeline, Inbox
triage and replies, AI Agents with simulation and an eval gate, webhooks and
CRM integrations.

Nothing reaches a customer until you approve it: sends, template submissions
and publishes are prepared first and committed only after your yes. Admins
choose what assistants may do in **Settings → AI assistants**.

The server is a hosted service operated by DeelFlows. Its source code is not
public; its use is covered by the [DeelFlows Terms](https://www.deelflows.com/terms)
and [Privacy Policy](https://www.deelflows.com/privacy).

### Connect any MCP client

Claude: **Settings → Connectors → Add custom connector**, paste the server URL.

Claude Code:

```bash
claude mcp add --transport http deelflows https://mcp.deelflows.com/mcp
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "deelflows": { "url": "https://mcp.deelflows.com/mcp" }
  }
}
```

ChatGPT, Codex and other clients: see the
[setup guide](https://www.deelflows.com/docs/integrations/ai-assistants).

## The Claude plugin

The `deelflows` plugin adds skills and commands on top of the MCP server.

In Claude Code:

```bash
/plugin marketplace add deelflows/claude-plugin
/plugin install deelflows@deelflows
```

Or add **DeelFlows** directly from the Claude Directory in claude.ai and Cowork.

Full guide, skills and commands: [plugins/deelflows/README.md](plugins/deelflows/README.md).

## Support

support@deelflows.com

## License

The plugin in this repository is MIT licensed; see [LICENSE](LICENSE).
