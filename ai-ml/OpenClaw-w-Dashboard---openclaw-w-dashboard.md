# Deploy OpenClaw (w/ Dashboard) on Railway

OpenClaw agent with dashboard and backups. Needs Hobby plan, about 2 GB RAM

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-w-dashboard)

## About

**Needs Railway's Hobby plan (or higher) and about 2 GB of RAM.** Measured on Railway with OpenClaw 2026.11.5, the service idles at about 1.75 GB. Trial (1 GB) and Free (0.5 GB) services run out of memory and restart in a loop.

OpenClaw is a personal AI agent that runs on your own server. Talk to it from the web Control UI, Telegram, WhatsApp, Discord, Slack and 20+ other chat apps. It can browse the web, run commands, manage files and work on tasks around the clock.

This is the **lite** template: the official OpenClaw image without a bundled browser, managed from OpenClaw's web dashboard (the Control UI). It skips the Chromium download and uses less memory once the agent works, since no browser runs. It adds the Railway pieces other OpenClaw templates leave to you: no build step, no shell needed to pair your browser, a config that cannot brick the service, and scheduled backups. Need the agent to drive a real headless Chrome? Deploy **OpenClaw (w/ Browser)** instead.

OpenClaw is one long-running gateway process. It needs a persistent disk for its config, sessions and workspace, a public HTTPS URL for the Control UI, and an API key for at least one AI provider.

This template deploys one service with a volume at `/data`. On first boot it onboards OpenClaw for you, connects your provider key and Telegram bot if you gave them, and starts the gateway on port 8080 behind Railway's HTTPS domain.

### Why this template instead of the others

| Common problem with other OpenClaw templates | This template |
|---|---|
| Builds from source on every deploy: slow, runs out of memory, breaks when a build tool changes | Pulls a prebuilt image. Deploys in about a minute. |
| "pairing required" or "Approve this browser", with no terminal to approve it | Browsers that log in with your token are approved automatically |
| "Application failed to respond" or `proxy_attribution_required` | Port, trusted proxy and allowed origins are set for Railway on every boot |
| The agent edits its own config and the service crash-loops | Config is checked and repaired on boot, with a fallback to the last good copy, plus a one-variable safe mode |
| Can't change the API key or model after setup | Keys and model are plain Railway variables. Change one and redeploy. |
| Everything lost after the agent breaks something | Automatic backups every 24 hours |
| `brew install` disappears after a redeploy | Homebrew and your home directory live on the volume |
| An OpenClaw release breaks the template | Each new release must pass 18 automated checks before new deploys get it |

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenClaw | `ghcr.io/hmseeb/openclaw-dashboard-railway:2026.11.5-r1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the OpenClaw gateway listens on. The public domain targets this port. |
| `GEMINI_API_KEY` | (secret) | Google Gemini API key (optional). |
| `OPENAI_API_KEY` | (secret) | OpenAI API key (optional). |
| `OPENCLAW_MODEL` | - | Primary model as provider/model, e.g. anthropic/claude-haiku-4-5. Leave empty for the provider default. Changing it later takes effect on the next deploy. |
| `ANTHROPIC_API_KEY` | (secret) | Anthropic API key. Set at least one provider key (here or below). You can add or change keys later; OpenClaw reads them from the environment. |
| `OPENCLAW_LOGIN_URL` | (secret) | Open this to log in. The token rides in the URL fragment, which the browser never sends to the server. |
| `OPENCLAW_SAFE_MODE` | false | Set to true and redeploy to start from a fresh config if OpenClaw broke itself. Your config, sessions and workspace stay on the volume. |
| `OPENROUTER_API_KEY` | (secret) | OpenRouter API key (optional). One key for hundreds of models. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Telegram bot token from @BotFather (optional). The bot is connected on first boot; approve your first DM in the Control UI. |
| `OPENCLAW_BACKUP_EVERY` | 24h | How often to back up config, sessions and workspace to /data/backups (7 daily and 4 weekly kept). Set to off to disable. |
| `OPENCLAW_GATEWAY_TOKEN` | (secret) | Your login secret for the Control UI. Generated for you; treat it like a password. |
| `OPENCLAW_AUTO_APPROVE_BROWSERS` | true | Approve browsers that log in with the gateway token automatically, so you never need a shell to pair a new device. Set to false to approve each device yourself. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/openclaw-w-dashboard)
