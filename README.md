# DeelFlows for Claude Code

Official [DeelFlows](https://deelflows.com) plugin marketplace for Claude Code.

The `deelflows` plugin connects Claude to your DeelFlows Workspace through the
DeelFlows MCP server, so you can ask in plain language and Claude builds it:
Meta-ready WhatsApp templates (headers, buttons, carousels, language
variants), Journeys, Segments, contact imports, the Deal pipeline, Inbox
triage and replies, AI Agents with simulation and an eval gate, webhooks and
CRM integrations.

## Install

```bash
/plugin marketplace add deelflows/claude-plugin
/plugin install deelflows@deelflows
```

Then run `/mcp`, pick **deelflows**, choose **Authenticate**, and run
`/deelflows:connect`.

Full guide, skills and commands: [plugins/deelflows/README.md](plugins/deelflows/README.md).
Docs: https://deelflows.com/docs/integrations/ai-assistants

## License

MIT — see [LICENSE](LICENSE).
