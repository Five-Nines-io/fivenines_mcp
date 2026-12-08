# Fivenines MCP Server

Connect your AI assistant to [Fivenines](https://fivenines.io) infrastructure monitoring. Ask in plain language what's down, pull an incident with its timeline, investigate a host or triage vulnerabilities.

This is a **remote MCP server**: nothing to install, nothing to self-host.

- **Endpoint:** `https://fivenines.io/mcp` (Streamable HTTP)
- **Authentication:** OAuth 2.0, read-only. An API key with write scope enables write tools.
- **Data hosting:** EU (Germany)
- **Docs:** https://fivenines.io/features/mcp-server

## Connect

**Claude (claude.ai, Desktop):** Settings > Connectors > Add custom connector, then paste `https://fivenines.io/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http fivenines https://fivenines.io/mcp
```

**Cursor and other MCP clients:**

```json
{
  "mcpServers": {
    "fivenines": { "url": "https://fivenines.io/mcp" }
  }
}
```

You approve the connection once through OAuth. No token to copy.

## What you can do

47 read-only tools cover metrics, servers, incidents, uptime monitors, cron jobs, TLS certificates, network devices, MQTT brokers, workflows, vulnerabilities, container images, dashboards, status pages, maintenance windows and Proxmox/Ceph clusters.

26 write tools (API key with write scope only) create and update monitors and cron jobs, acknowledge, mute, resolve and comment on incidents, and put hosts in maintenance. No tool deletes data.

## Example prompts

- "Which of my servers are down right now, and since when?"
- "Show me last night's incident on web-01 with its full timeline."
- "Which hosts have critical vulnerabilities I should patch first?"

## Pricing

Included in all Fivenines plans. 14-day free trial, no credit card: https://fivenines.io

## Support

contact@fivenines.io
