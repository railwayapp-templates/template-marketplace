# Deploy Hermes Agent on Railway

Hermes Agent 1.0.8 with Webapp, Telegram, Discord, Slack, web search

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-gateway-webapp-secure)

## About

Hermes Agent is Nous Research's open-source, self-improving AI agent (MIT). This template runs it 24/7 on Railway as a messaging bot for Telegram, Discord and Slack, and serves the official **Hermes Webapp** (Hermes Desktop in your browser) on your Railway domain, behind a password generated at deploy time.

One service runs the official `nousresearch/hermes-agent` image, pinned to v1.0.8. Inside it, s6 supervises the messaging gateway, restarting it if it crashes, and the gateway serves the Webapp on port 9120. Everything Hermes knows (config, API keys, chats, memories, skills, scheduled jobs) lives on one volume at `/opt/data`, so redeploys and upgrades keep it. An optional SearXNG service on Railway's private network gives the agent free web search without an API key.

**Why this template**
- The official image, pinned and tested. Some popular Hermes templates use a third-party wrapper, install from Hermes' `main` branch, or default to `latest`; this one uses none of them.
- It serves the official Webapp. The old `hermes dashboard` is deprecated, and this template doesn't use a custom admin panel either.
- The UI always requires sign-in. The password is generated at deploy and kept in Variables rather than printed in deploy logs. Hermes won't serve the UI at all without a sign-in method, and the agent's API server is reachable only from inside the container.
- Set up entirely from variables: provider key, default model, bot tokens and allowlists. No setup wizard to click through.
- A nightly `hermes backup` zip, keeping the last 7. The zips are stored on the same volume, so turn on Railway volume backups if you want copies kept somewhere else.
- Uses 1 volume, so it deploys on Trial and Free plans.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SearXNG | `searxng/searxng:2026.12.20-7338ddb46` | Worker |
| Hermes | `nousresearch/hermes-agent:v1.0.8` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SEARXNG_SECRET` | SearXNG | (secret) | Generated |
| `TZ` | Hermes | UTC | - |
| `PORT` | Hermes | 9120 | - |
| `BACKUP_KEEP` | Hermes | 7 | Nightly hermes backup zips to keep (blank disables) |
| `SEARXNG_URL` | Hermes | - | Private web search |
| `NOUS_API_KEY` | Hermes | (secret) | Optional Nous Portal key |
| `OPENAI_API_KEY` | Hermes | (secret) | Optional OpenAI key |
| `SLACK_APP_TOKEN` | Hermes | (secret) | Optional xapp- token (Socket Mode) |
| `SLACK_BOT_TOKEN` | Hermes | (secret) | Optional xoxb- token |
| `ANTHROPIC_API_KEY` | Hermes | (secret) | Optional Anthropic key |
| `DISCORD_BOT_TOKEN` | Hermes | (secret) | Optional Discord bot token |
| `WEBAPP_PUBLIC_URL` | Hermes | - | Public URL of the Webapp (change if you add a custom domain) |
| `OPENROUTER_API_KEY` | Hermes | (secret) | OpenRouter key (openrouter.ai/keys). Can be added after deploy |
| `TELEGRAM_BOT_TOKEN` | Hermes | (secret) | Optional: bot token from @BotFather |
| `BACKUP_INTERVAL_SEC` | Hermes | 86400 | - |
| `SLACK_ALLOWED_USERS` | Hermes | - | Optional Slack user IDs |
| `HERMES_DEFAULT_MODEL` | Hermes | - | Optional default model id |
| `DISCORD_ALLOWED_USERS` | Hermes | - | Optional Discord user IDs |
| `TELEGRAM_ALLOWED_USERS` | Hermes | - | Optional: comma-separated Telegram user IDs |
| `GATEWAY_ALLOW_ALL_USERS` | Hermes | false | Keep false: unknown users get a pairing code |
| `HERMES_DEFAULT_PROVIDER` | Hermes | - | Blank picks it from your key. Or: openrouter, anthropic, openai-api, nous-api |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | Hermes | (secret) | Session signing key (generated) |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | Hermes | (secret) | Webapp password (generated) |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | Hermes | (secret) | Webapp username |

## Configuration

- **Start command:** `/bin/sh -c "echo '{use_default_settings: true, server: {limiter: false, image_proxy: false}, search: {formats: [html, json]}}' > /etc/searxng/settings.yml && exec /usr/local/searxng/entrypoint.sh"`
- **Start command:** `/opt/hermes/docker/entrypoint-dispatch.sh /bin/sh -c "hermes config set webapp.enabled true && hermes config set webapp.host 0.0.0.0 && hermes config set webapp.port ${PORT:-9120} && hermes config set webapp.public_url ${WEBAPP_PUBLIC_URL} && { [ -z ${HERMES_DEFAULT_PROVIDER:-} ] || hermes config set model.provider ${HERMES_DEFAULT_PROVIDER}; } && { [ -z ${HERMES_DEFAULT_MODEL:-} ] || hermes config set model.default ${HERMES_DEFAULT_MODEL}; } && { [ -z ${BACKUP_KEEP:-} ] || { while sleep ${BACKUP_INTERVAL_SEC:-86400}; do hermes backup -k ${BACKUP_KEEP:-7}; done & }; } && exec hermes gateway run"`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermes-agent-gateway-webapp-secure)
