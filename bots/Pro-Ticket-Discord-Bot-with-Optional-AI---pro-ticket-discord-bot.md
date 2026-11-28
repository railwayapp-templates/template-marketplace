# Deploy Pro Ticket Discord Bot with Optional AI on Railway

Ticket bot. 3 languages (PT, ES, EN). Web panel for stats, reports & config

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pro-ticket-discord-bot)

## About

> 📖 **Full step-by-step guide in 3 languages on the official website:** [Pro Ticket](https://prosystem.up.railway.app/pt-BR) — follow the tutorial there to deploy this template, from creating the Discord application to publishing your ticket panel.
>
> Go straight to the guide: [Português](https://prosystem.up.railway.app/pt-BR/install) · [English](https://prosystem.up.railway.app/en-US/install) · [Español](https://prosystem.up.railway.app/es-ES/install)

Professional Discord ticket bot with optional **AI auto-support**, web panel 2.0 (live ticket inbox + **Team Chat** for staff), 30+ slash commands, Steam OAuth, smart tags, transcripts, and reports. Languages: PT-BR, EN-US, ES-ES. One-click deploy — provide bot token, client secret, and server ID.

Railway provides MongoDB, SSL, and scaling. This template pre-configures env vars and DB connection. You only set Discord credentials; the rest (including `AI_MASTER_KEY` for encrypting AI API keys stored in the panel) is auto-configured. Steam verification needs Public Networking on port **8080**.

### Keep Auto Deploy enabled

After deploy, open Railway → bot service → **Settings → Source**. Under **Branch connected to production**, click **Enable** next to **Auto deploy** (it may show as disabled after the template install). With Auto Deploy on, Railway pulls new commits from `main` when we publish updates. If you leave it disabled, your project stays on the build from the day you deployed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Pro Ticket Bot | [jorgehenrrique/docker-discord-bot-pro-ticket](https://github.com/jorgehenrrique/docker-discord-bot-pro-ticket) | Web service |
| MongoDB | `mongo:8.2.4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Pro Ticket Bot | 8080 | API PORT |
| `BASE_URL` | Pro Ticket Bot | - | URL API |
| `GUILD_ID` | Pro Ticket Bot | - | ID do servidor Discord |
| `NODE_ENV` | Pro Ticket Bot | production | Produção para iniciar os recursos completos |
| `BOT_TOKEN` | Pro Ticket Bot | (secret) | Token do bot |
| `MONGO_URI` | Pro Ticket Bot | - | Conexão do banco de dados |
| `AI_MASTER_KEY` | Pro Ticket Bot | - | Master key da criptografia das chaves de API da IA (auto geração) |
| `STEAM_API_KEY` | Pro Ticket Bot | (secret) | Chave API Steam para visualizar imagens do perfil, opcional |
| `SERVER_HOSTNAME` | Pro Ticket Bot | - | URL API |
| `DISCORD_CLIENT_SECRET` | Pro Ticket Bot | (secret) | Client Secret do bot |
| `MONGOPORT` | MongoDB | 27017 | - |
| `MONGOPASSWORD` | MongoDB | (secret) | - |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | - |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | - |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`

**Category:** Bots · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/pro-ticket-discord-bot)
