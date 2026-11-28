# Deploy HA-MCP on Railway

OAuth-protected MCP server to control Home Assistant with AI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-ha-mcp)

## About

This template deploys HA-MCP, an OAuth-protected MCP server that lets Claude, ChatGPT and other AI assistants search, control and automate your Home Assistant.

This template runs the unmodified upstream ha-mcp 9.2.0 image, the MIT-licensed homeassistant-ai/ha-mcp server, as one service with a public HTTPS domain and a volume at /home/mcpuser/.ha-mcp. It is independent community packaging and is not affiliated with or endorsed by Home Assistant or the Open Home Foundation.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ha-mcp | `ghcr.io/onepush-dev/ha-mcp:9.2.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MCP_BASE_URL` | - | Public URL of this server used in OAuth metadata; defaults to the Railway domain. Change it if you add a custom domain. |
| `HOMEASSISTANT_URL` | - | Required. URL of your Home Assistant, reachable from the internet (e.g. your Nabu Casa remote URL or a Cloudflare Tunnel hostname). LAN-only addresses like homeassistant.local will not work. |
| `MCP_SETTINGS_SECRET_PATH` | (secret) | Secret URL path of the web settings page. Open your Railway domain, then this path, then /settings. Generated per deploy; keep it private. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/mcpuser/.ha-mcp`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-ha-mcp)
