# Deploy MemPalace on Railway

Always-on MemPalace AI memory server over HTTP MCP with token auth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-mempalace-mcp-hub)

## About

This template runs MemPalace as an always-on, token-protected HTTP MCP hub, so all your AI clients can share one persistent memory palace.

MemPalace stores your conversation history as verbatim text and retrieves it with semantic search, and this template keeps that palace on infrastructure you control.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mempalace | `ghcr.io/onepush-dev/mempalace:3.12.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MEMPALACE_MCP_HTTP_TOKEN` | (secret) | Bearer token every MCP client must send as an Authorization Bearer header to reach /mcp and /statusz. Generated per deploy; keep it secret. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-mempalace-mcp-hub)
