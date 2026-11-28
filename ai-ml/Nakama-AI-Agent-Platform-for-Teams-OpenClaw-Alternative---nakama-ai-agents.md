# Deploy Nakama | AI Agent Platform for Teams (OpenClaw Alternative) on Railway

Nakama AI agents for teams: chat, tools, memory, Telegram and Slack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nakama-ai-agents)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/nakama-ai-agents?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=nakama-ai-agents)

[Nakama](https://github.com/ahmadrosid/nakama) is an AI agent platform built for teams. You chat with agents in a dashboard that feels like ChatGPT, and each agent has its own prompt, tools, skills, memory and MCP servers, plus channels in Telegram, WhatsApp, Discord and Slack. One server holds many organizations with invites and roles, and agents are isolated from each other. It's the same class of tool as OpenClaw or Hermes Agent, made for a team instead of one operator. This template runs a pinned Nakama release with your admin account created on first boot.

One container with a volume. Nakama keeps everything in SQLite on the volume: users, organizations, agents, chats, memory, files and installed skills.

On first boot the server creates your admin account from `NAKAMA_SEED_ADMIN_EMAIL` and `NAKAMA_SEED_ADMIN_PASSWORD`, so the setup page is closed before anyone else can reach it. API keys and channel tokens you save in Nakama are encrypted with `NAKAMA_SECRETS_KEY`, generated when you deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Nakama | `ghcr.io/ahmadrosid/nakama:0.4.72` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 4310 | Same port, for Railway's router - leave as is |
| `NAKAMA_PORT` | 4310 | Port Nakama listens on - leave as is |
| `NAKAMA_SECRETS_KEY` | (secret) | Encrypts stored API keys and tokens - auto-generated, keep it with your backups; losing it loses saved secrets |
| `NAKAMA_WEB_PUBLIC_URL` | - | Public URL for OAuth callbacks and shared links - set it to your custom domain when you add one |
| `NAKAMA_SEED_ADMIN_NAME` | Admin | Admin display name |
| `NAKAMA_SEED_ADMIN_EMAIL` | - | Your email - the admin login, created on first boot so the setup page is never open to strangers |
| `NAKAMA_SEED_ADMIN_PASSWORD` | (secret) | Admin password, set on first boot only - copy it from here to log in, then change it in Nakama |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/nakama/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/nakama-ai-agents)
