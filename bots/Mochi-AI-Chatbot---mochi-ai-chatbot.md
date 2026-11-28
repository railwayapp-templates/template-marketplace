# Deploy Mochi AI Chatbot on Railway

Self-hosted AI chatbot for Discord, Telegram, Slack and your website

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mochi-ai-chatbot)

## About

Mochi is an open source AI chatbot you run yourself. Give it a name, a personality and your own documents, then connect it to Discord, Telegram, Slack, QQ, LINE or a chat window on your website. It remembers the people it talks to, and a web dashboard shows exactly what it remembers and lets you make it forget.

More details: https://www.mochichatbot.com

This template deploys Mochi from its prebuilt Docker image together with a PostgreSQL database, so bots, memory, knowledge files and settings survive every redeploy without a volume. Railway gives it a public HTTPS address, which the website chat widget and the dashboard use. During deploy you can paste a Flatkey API key (new Flatkey accounts get $1 in free credit), or leave it empty and add it later in the dashboard. After the first deploy, open your Railway URL with /dashboard at the end, copy the one-time setup code from the service logs, and choose an admin password. Mochi needs one instance only.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| am-young-fun/mochi:latest | `ghcr.io/am-young-fun/mochi:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | am-young-fun/mochi:latest | 3000 | Leave it as 3000 |
| `ADMIN_TOKEN` | am-young-fun/mochi:latest | (secret) | Your login password. By default empty, for the first time dashboard visit to initialize this value. |
| `TRUST_PROXY` | am-young-fun/mochi:latest | 1 | Please leave it as '1'. |
| `DATABASE_URL` | am-young-fun/mochi:latest | - | Mochibot will use RAM memory to remember things on empty value which means it will forget about everything after a restart. You can create a postgresql on Railway and we'll use it automatically. Or use DATABASE_URL to use specific postgresql database. |
| `FLATKEY_API_KEY` | am-young-fun/mochi:latest | (secret) | Must-have key so to ensure API. Check more details at https://mochichatbot.com To get your key, visit https://console.flatkey.ai |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Bots

[View on Railway →](https://railway.com/deploy/mochi-ai-chatbot)
