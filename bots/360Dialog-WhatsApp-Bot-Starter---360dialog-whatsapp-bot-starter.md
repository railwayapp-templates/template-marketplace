# Deploy 360Dialog WhatsApp Bot Starter on Railway

WhatsApp echo bot on 360Dialog + Chat SDK. Sets channel webhook on startup.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/360dialog-whatsapp-bot-starter)

## About

360Dialog WhatsApp Bot Starter is an echo bot for WhatsApp, built on Vercel's Chat SDK and the 360Dialog adapter. It replies to every message with the same text, and is a starting point for support bots, AI agents and notification flows on a WhatsApp number hosted by 360Dialog.

The bot is a single Node.js service with no database. Deploying it needs the phone number's API key and platform secret from the 360Dialog Hub. Railway builds the service, gives it a public HTTPS domain, and starts it. On startup, the bot points the number's webhook at this deployment, replacing the current one, and verifies every incoming webhook against its signature. If the webhook can't be set, the service exits and Railway restarts it. Conversation state is kept in memory, so it resets on restart, and the service should run as a single instance.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| whatsapp-bot-starter | [360Dialog-berlin/whatsapp-bot-starter](https://github.com/360Dialog-berlin/whatsapp-bot-starter) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port used for listening to HTTP connections. Must match the port under Settings → Networking. |
| `D360_API_KEY` | (secret) | The 360Dialog channel's API key. Used for sending messages. |
| `D360_WEBHOOK_SECRET` | (secret) | The 360Dialog channel's webhook secret (also referred to as a "platform secret"). Used for validating webhooks. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Bots · **Languages:** TypeScript

[View on Railway →](https://railway.com/deploy/360dialog-whatsapp-bot-starter)
