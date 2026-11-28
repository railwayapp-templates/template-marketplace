# Deploy OpenClaw AI Agent (Telegram + Browser) on Railway

Telegram AI agent that browses the web for you. Needs Railway Hobby plan

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-ai-agent-telegram-browser)

## About

**Needs Railway's Hobby plan (or higher) and about 2 GB of RAM.** Measured on Railway with OpenClaw 2026.11.5, the agent idles at about 1.8 GB and reaches about 3 GB while it browses with Chromium. Trial (1 GB) and Free (0.5 GB) services run out of memory and restart in a loop.

Your own AI agent, living in a Telegram chat. Message it like a friend and it answers, remembers the conversation, runs scheduled tasks and messages you back. It also has a real Chromium browser, so it can open pages, read them, click and fill in forms for you.

It runs [OpenClaw](https://github.com/openclaw/openclaw) on your Railway account with the official Chromium image. You bring a Telegram bot token and an AI provider key; the template does the rest on first boot.

OpenClaw is one long-running gateway process. It talks to Telegram by long polling, so your bot works without webhooks or any extra setup. It keeps its config, chat sessions, memory and workspace on a Railway volume at `/data`, and serves a web Control UI on a public HTTPS URL where you approve who may talk to the bot.

On first boot the template onboards OpenClaw, connects the provider key and the Telegram bot you entered, and starts the gateway on port 8080.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenClaw | `ghcr.io/hmseeb/openclaw-browser-railway:2026.11.5-r1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the OpenClaw gateway listens on. The public domain targets this port. |
| `GEMINI_API_KEY` | (secret) | Google Gemini API key (optional). |
| `OPENAI_API_KEY` | (secret) | OpenAI API key (optional). |
| `OPENCLAW_MODEL` | - | Primary model as provider/model, e.g. anthropic/claude-haiku-4-5. Leave empty for the provider default. Changing it later takes effect on the next deploy. |
| `ANTHROPIC_API_KEY` | (secret) | AI provider key for your agent. Set at least one: this, or OpenAI, OpenRouter or Gemini below. You can change keys later and redeploy. |
| `OPENCLAW_LOGIN_URL` | (secret) | Open this to log in. The token rides in the URL fragment, which the browser never sends to the server. |
| `OPENCLAW_SAFE_MODE` | false | Set to true and redeploy to start from a fresh config if OpenClaw broke itself. Your config, sessions and workspace stay on the volume. |
| `OPENROUTER_API_KEY` | (secret) | OpenRouter API key (optional). One key for hundreds of models. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Your Telegram bot token. In Telegram, message @BotFather, send /newbot, pick a name and a username ending in bot, and paste the token here. Optional: you can add it later and redeploy. After deploy, DM your bot and approve the pairing code in the Control UI. |
| `OPENCLAW_BACKUP_EVERY` | 24h | How often to back up config, sessions and workspace to /data/backups (7 daily and 4 weekly kept). Set to off to disable. |
| `OPENCLAW_GATEWAY_TOKEN` | (secret) | Your login secret for the Control UI. Generated for you; treat it like a password. |
| `OPENCLAW_AUTO_APPROVE_BROWSERS` | true | Approve browsers that log in with the gateway token automatically, so you never need a shell to pair a new device. Set to false to approve each device yourself. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/openclaw-ai-agent-telegram-browser)
