# Deploy QwenPaw (Official Image) on Railway

Personal AI agent with memory, skills, MCP, browser, Telegram and Discord

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/qwenpaw-official-image)

## About

QwenPaw is a personal AI agent workstation from the AgentScope team (formerly CoPaw). It chats with you in a web console and in your messaging apps (Telegram, Discord, DingTalk, Feishu, QQ and more), remembers across conversations, runs scheduled jobs, browses the web with a built-in Chromium, and grows with Skills and MCP servers.

This template runs upstream's own Docker image, unmodified, pinned to QwenPaw 2.3.0.post1 so a redeploy never pulls a surprise upgrade. One service, one volume:

- **qwenpaw**: the web console, API, agents, channels and a headless Chromium for the browser tool, on one public URL
- **/data volume**: agents, memory, skills, chats, settings, backups, your login and your saved provider keys

Login is switched on from the very first request with a generated password, so the public URL is never an open agent with a shell tool. Everything survives redeploys: the login, the encryption key for stored API keys, and every agent's memory live on the volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| qwenpaw | `agentscope/qwenpaw:v2.3.0.post1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8088 | Same as QWENPAW_PORT, for Railway's routing. |
| `QWENPAW_PORT` | 8088 | Port the web console and API listen on. |
| `QWENPAW_BACKUP_DIR` | /data/working.backups | Backups made from Settings. |
| `QWENPAW_SECRET_DIR` | (secret) | Login, session signing key and encrypted provider keys. |
| `QWENPAW_WORKING_DIR` | /data/working | Agents, memory, skills, chats and config.json. |
| `QWENPAW_AUTH_ENABLED` | true | Require login for the console and API. Keep on: the URL is public. |
| `QWENPAW_AUTH_PASSWORD` | (secret) | Login password, applied on first boot only. Copy it from here to sign in. |
| `QWENPAW_AUTH_USERNAME` | (secret) | Login username, applied on first boot only. |

## Configuration

- **Start command:** `/bin/sh -c "mkdir -p /var/log && touch /var/log/app.out.log /var/log/app.err.log && (tail -F /var/log/app.out.log /var/log/app.err.log &) && exec /entrypoint.sh"`
- **Healthcheck:** `/api/version`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/qwenpaw-official-image)
