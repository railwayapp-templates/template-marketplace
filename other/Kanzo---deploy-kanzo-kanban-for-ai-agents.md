# Deploy Kanzo on Railway

Self-hosted kanban board with MCP for humans and AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-kanzo-kanban-for-ai-agents)

## About

Kanzo is an open-source kanban board that doubles as an MCP server, so coding agents can read tasks, move cards and comment alongside you. It suits developers wanting shared boards their agents can update without a SaaS account.

Kanzo is an open-source kanban board with an MCP server, released under AGPL-3.0, and this template runs the upstream v0.4.1 release binary behind a password gate.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kanzo | `ghcr.io/onepush-dev/kanzo:0.4.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `KANZO_PASSWORD` | (secret) | Generated login password for the board (user admin) and the Bearer token for remote MCP clients at /mcp. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-kanzo-kanban-for-ai-agents)
