# Deploy Discord Bot Starter (discord.py 2.7, Postgres) on Railway

Python Discord bot with slash commands, reminders and tags in Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/discord-bot-starter-discordpy-27-postgre)

## About

A Python Discord bot that works as soon as you paste its token: slash commands for help, latency, reminders and per-server tags, with state in Postgres so nothing is lost on redeploy. Built on discord.py 2.7 with no privileged intents. It is a starter: eject the repo and add your own commands.

A Discord bot is a long-running process that keeps a WebSocket connection to Discord's gateway and answers slash commands. It needs no public port, but it must stay online, reconnect after network blips, and keep its data somewhere safer than the container disk. This community template runs the bot from a pinned Python 3.13 image with every dependency pinned, connects it to a Railway Postgres over the private network, and creates its tables on first start. Slash commands are registered with Discord only when they change. A small private `/healthz` endpoint answers Railway's healthcheck, and a missing or wrong token is logged clearly instead of crash-looping the deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Bot | [baranberkay96/discord-bot-railway](https://github.com/baranberkay96/discord-bot-railway) (branch: main) (root: /services/bot) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Bot | 8080 | Port of the private /healthz endpoint for Railway's healthcheck (no public domain). |
| `LOG_LEVEL` | Bot | INFO | DEBUG, INFO, WARNING or ERROR. |
| `BOT_ACTIVITY` | Bot | /help | Text shown as the bot's 'Playing' status. Empty: none. |
| `DATABASE_URL` | Bot | - | Postgres for reminders and tags (private network). Empty: those commands are off. |
| `DISCORD_TOKEN` | Bot | (secret) | Required: your bot token (Discord Developer Portal, your application, Bot, Reset Token). |
| `DISCORD_GUILD_ID` | Bot | - | Optional server id: slash commands sync to this server instantly (for development). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL; the bot reads it as DATABASE_URL. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/healthz`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Bots · **Tags:** discord, discord-bot, discord.py, python, bot · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/discord-bot-starter-discordpy-27-postgre)
