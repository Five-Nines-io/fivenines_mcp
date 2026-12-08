# Fivenines MCP Server

Connect your AI assistant to [Fivenines](https://fivenines.io) infrastructure monitoring. Ask in plain language what's down, pull an incident with its timeline, investigate a host or triage vulnerabilities.

This is a **remote MCP server**: nothing to install, nothing to self-host.

- **Endpoint:** `https://fivenines.io/mcp` (Streamable HTTP)
- **Authentication:** OAuth 2.0, scoped to your role. A client asks for read + act by default and can ask for read only; read-only API tokens are also available for clients that accept a bearer token. Every write tool is annotated as such, so Claude asks before each write.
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

50 read-only tools cover metrics, servers, incidents, uptime monitors, cron jobs, TLS certificates, network devices, MQTT brokers, workflows, vulnerabilities, Docker images, dashboards, status pages, maintenance windows, services, notification channels and Proxmox, Ceph and MongoDB clusters.

28 write tools (read + act connection only, within your role's permissions) create and update monitors and cron jobs, acknowledge, mute, resolve and comment on incidents, pause and resume workflows, and put hosts and devices in maintenance. Every write supports a dry run.

### What the write tools can send, publish or delete

- **Send:** commenting on, resolving or publishing a public incident emails your status page subscribers; scheduling a maintenance window emails them too; activating an alert lets it notify its channels.
- **Publish:** an incident, or an organization-wide announcement, can be shown on or hidden from your public status pages.
- **Delete:** turning a collector off on an instance (`update_instance`) deletes that collector's stored records for the instance and resolves its open alerts, which notifies status page subscribers and PagerDuty. No other tool deletes data; a cancelled maintenance window is kept for history.
- **Not possible:** no tool changes users, roles, tokens or access, and no tool makes payments.

## Example prompts

- "Which of my servers are down right now, and since when?"
- "Show me last night's incident on web-01 with its full timeline."
- "Which hosts have critical vulnerabilities I should patch first?"

## Pricing

Included in all Fivenines plans. 14-day free trial, no credit card: https://fivenines.io

## Support

contact@fivenines.io
