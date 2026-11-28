# Deploy Telegram Bot Starter (python-telegram-bot 22, Postgres) on Railway

Python Telegram bot on webhooks with notes, reminders and Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/telegram-bot-starter-python-telegram-bot)

## About

A Python Telegram bot that works as soon as you paste the token from @BotFather: it registers its own webhook on the Railway domain, answers commands for notes and reminders, and keeps its data in Postgres. Built on python-telegram-bot 22. It is a starter: eject the repo and add your own handlers.

Telegram delivers messages to bots either by long polling or by calling a webhook URL. Webhooks are the efficient choice for an always-on bot, but they need a public HTTPS address, a secret so nobody else can post fake updates, and a process that stays up. This community template gives the bot a Railway domain, sets the webhook to `https://{your-domain}/telegram` at every start, checks Telegram's secret header on every call, and falls back to polling when there is no domain. State lives in a Railway Postgres on the private network; tables are created on first start. A `/healthz` endpoint answers Railway's healthcheck, and a missing or wrong token is logged clearly (never the token itself) instead of crash-looping.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Bot | [baranberkay96/telegram-bot-railway](https://github.com/baranberkay96/telegram-bot-railway) (branch: main) (root: /services/bot) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL; the bot reads it as DATABASE_URL. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Bot | 8080 | Port for the webhook and /healthz (Railway's public domain points here). |
| `BOT_MODE` | Bot | webhook | webhook (Telegram calls https://{domain}/telegram) or polling. Without a public domain: polling. |
| `LOG_LEVEL` | Bot | INFO | DEBUG, INFO, WARNING or ERROR. The token is never logged. |
| `DATABASE_URL` | Bot | - | Postgres for notes, reminders and chats (private network). Empty: those commands are off. |
| `ADMIN_USER_IDS` | Bot | - | Optional Telegram user ids (comma-separated) allowed to use /stats. Find yours with /id. |
| `WEBHOOK_SECRET` | Bot | (secret) | Secret header Telegram sends with every webhook call; other requests get 403. |
| `TELEGRAM_API_URL` | Bot | - | Optional self-hosted Bot API server URL. Empty: https://api.telegram.org. |
| `TELEGRAM_BOT_TOKEN` | Bot | (secret) | Required: the token from @BotFather (/newbot, or /mybots, your bot, API Token). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Bots · **Tags:** telegram, telegram-bot, python-telegram-bot, python, bot · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/telegram-bot-starter-python-telegram-bot)
