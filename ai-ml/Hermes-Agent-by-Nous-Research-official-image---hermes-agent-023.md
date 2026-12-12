# Deploy Hermes Agent by Nous Research (official image) on Railway

Self-improving AI agent by Nous Research, dashboard behind a login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-023)

## About

Hermes Agent is the open-source, self-improving AI agent from Nous Research. It remembers you across sessions, writes and refines its own skills, runs scheduled tasks, and talks to you from Telegram, Discord, Slack, WhatsApp, Signal or the web dashboard. It works with any model provider: OpenRouter, Anthropic, OpenAI, Google, Nous Portal or your own endpoint.

Hermes runs as a long-lived gateway process that keeps its memory, skills, sessions and configuration on disk. In production it needs a persistent volume, an always-on process, and a dashboard that only you can open: since June 2026, Hermes refuses to serve the dashboard on a public address without an auth provider.

This template runs the official `nousresearch/hermes-agent` image, pinned to v0.23.6, with the gateway and the web dashboard supervised together. The dashboard is behind a username and a generated password, and all state lives on a Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermes-agent | `nousresearch/hermes-agent:v0.23.6` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the Hermes dashboard listens on |
| `HERMES_DASHBOARD` | 1 | Run the web dashboard next to the gateway |
| `DISCORD_BOT_TOKEN` | (secret) | Discord bot token, to chat with Hermes in Discord |
| `OPENROUTER_API_KEY` | (secret) | OpenRouter key for the model. You can also add provider keys and pick the model in the dashboard |
| `TELEGRAM_BOT_TOKEN` | (secret) | Telegram bot token from @BotFather, to chat with Hermes in Telegram |
| `DISCORD_ALLOWED_USERS` | - | Comma-separated Discord user IDs allowed to use the bot |
| `HERMES_DASHBOARD_HOST` | 0.0.0.0 | Dashboard bind address |
| `HERMES_DASHBOARD_PORT` | - | Dashboard port (same as PORT) |
| `TELEGRAM_ALLOWED_USERS` | - | Comma-separated Telegram user IDs allowed to use the bot. Set this, or nobody can use it |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | (secret) | Signs dashboard sessions (generated). Changing it logs everyone out |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | (secret) | Dashboard login password (generated). Read it here after deploy |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | (secret) | Dashboard login username |

## Configuration

- **Start command:** `/opt/hermes/docker/entrypoint-dispatch.sh gateway run`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermes-agent-023)
