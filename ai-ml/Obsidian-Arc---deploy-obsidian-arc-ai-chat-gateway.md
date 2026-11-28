# Deploy Obsidian Arc on Railway

Self-hosted multi-user AI chat and OpenAI-compatible API gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-obsidian-arc-ai-chat-gateway)

## About

Obsidian Arc is an open-source, self-hosted multi-user AI chat service and API gateway.

Obsidian Arc is an MIT-licensed, self-hosted multi-user AI chat service and OpenAI/Anthropic-compatible API gateway. It is unrelated to the Obsidian note-taking app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| obsidian-arc | `ghcr.io/onepush-dev/obsidian-arc:0.12.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `OBSIDIAN_PUBLIC_URL` | - | Public HTTPS address used for OAuth callbacks, OIDC issuer and email links (Railway domain) |
| `OBSIDIAN_SECRET_KEY` | (secret) | Key that encrypts stored provider credentials (generated, 64 chars); keep it or saved keys become unreadable |
| `OBSIDIAN_ADMIN_PASSWORD` | (secret) | Password for the super-admin account 'admin', created on first boot (generated per deploy) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-obsidian-arc-ai-chat-gateway)
