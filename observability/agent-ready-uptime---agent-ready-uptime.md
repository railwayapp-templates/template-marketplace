# Deploy agent-ready-uptime on Railway

Agent-ready uptime monitoring: uptime, llms.txt, AI crawlers and MCP tools.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-ready-uptime)

## About

agent-ready-uptime is agent-ready uptime monitoring, open source (MIT): it checks that your sites are up, that their TLS certificates and domains aren't about to expire, and that AI agents can still use them: llms.txt and the other agent files, whether AI crawlers such as GPTBot and ClaudeBot get in, and whether an MCP server's tools changed. Alerts go to Discord or Slack, and it serves a status page.

The template runs the published Docker image (ghcr.io/geeks-accelerator/agent-ready-uptime) as one small service. Set SITES to the sites to watch (full URLs, comma-separated) and, if you want alerts, DISCORD_WEBHOOK_URL or SLACK_WEBHOOK_URL. On first start it discovers each site's sitemaps, agent files, MCP server and crawler access, then checks the homepage every minute and the rest every half hour to hourly. A volume keeps its state (the last results, MCP tool lists and 24 hours of response times), so a redeploy doesn't alert again. The service's public URL is the status page, which refreshes itself and changes nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agent-ready-uptime | `ghcr.io/geeks-accelerator/agent-ready-uptime:latest` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `SITES` | The sites to watch: full URLs, comma-separated, e.g. https://example.com,https://docs.example.com |
| `SLACK_WEBHOOK_URL` | Optional. A Slack incoming webhook (https://hooks.slack.com/services/...) for alerts. |
| `DISCORD_WEBHOOK_URL` | Optional. A Discord webhook (https://discord.com/api/webhooks/...) for alerts. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.agent-ready-uptime`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/agent-ready-uptime)
