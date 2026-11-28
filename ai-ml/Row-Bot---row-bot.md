# Deploy Row-Bot on Railway

Your own private AI assistant with tools, memory and schedules

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/row-bot)

## About

Row-Bot is a free, open-source AI assistant that's yours alone: chat, web search, a real browser it can use for you, memory that lasts, documents, code, and workflows that run on a schedule. On Railway it's always on, and you open it from any browser, on a computer or a phone.

This template runs Row-Bot's published image (`ghcr.io/siddsachar/row-bot:latest`) as one service, with a volume at `/data` for everything it keeps: chats, memory, files and saved sign-ins. Railway gives it its own `up.railway.app` address.

After the deploy, open that address and paste the setup code from the service's **Variables** (`ROW_BOT_SETUP_CODE`). That makes you its only owner, and you can then sign in your other devices from Row-Bot's settings. Then choose how Row-Bot thinks: your ChatGPT or Claude plan, or an API key.

New versions install by themselves overnight while automatic updates are on (the service's **Settings › Source**). Railway backs up volumes only on its Pro plan, so download a backup from Row-Bot's **Settings › Data** now and then.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| row-bot | `ghcr.io/siddsachar/row-bot:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Railway's port for the service. Row-Bot listens on 8080. Leave as is. |
| `ROW_BOT_HOSTED_BY` | railway | Tells Row-Bot it runs on Railway, so its pages use Railway's words and links. Leave as is. |
| `ROW_BOT_PUBLIC_URL` | - | The address you open Row-Bot at, filled in from the service's Railway domain. Leave as is. |
| `ROW_BOT_SETUP_CODE` | - | Your one-time setup code, made new for each deploy. Copy it from here to sign in to Row-Bot the first time. |
| `ROW_BOT_TRUSTED_PROXY_CIDRS` | 100.64.0.0/10 | Railway's proxy addresses, so Row-Bot sees each visitor's own address. Leave as is. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/row-bot)
