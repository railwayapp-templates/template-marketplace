# Deploy OpenClaw on Railway

Self-hosted OpenClaw AI agent with a browser setup wizard and backups.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-openclaw)

## About

![OpenClaw setup wizard for choosing an AI provider and connecting chat channels](https://github.com/user-attachments/assets/28640eec-fa35-42f2-ba56-cb1fbb9525de)

OpenClaw is the open-source personal AI agent with **390,000+ GitHub stars**. It chats with you from Telegram, Discord, Slack and other messaging apps, and can browse the web, run commands and work on scheduled tasks. This template runs OpenClaw on Railway behind a password-protected browser wizard, so you never need a terminal. A ChatGPT Plus or Claude Pro subscription costs $20/month. Self-hosted OpenClaw runs for about $3–5/month plus the AI API usage you actually use, with your memory and settings on your own volume.

---

OpenClaw is a long-running agent, not a chat page. It has to stay online to answer messages, hold bot tokens and API keys safely, and keep its memory between restarts. Self-hosting usually means a VPS, a process manager, a reverse proxy with TLS, and editing JSON config over SSH whenever you add a channel or change models.

This template replaces those steps with a web wrapper. On Railway you get automatic HTTPS, a health check that restarts the service if it stops responding, and a volume that keeps state across every redeploy. Onboarding, channel setup, device pairing, config edits, logs and backups all happen in the browser, protected by a password you choose.

**Set `SETUP_PASSWORD` when you deploy.** It has no default, and the `/setup` wizard stays locked with an error until it's set. Anyone with that password can change the agent's config, so use a long, unique one.

Typical cost: **~$3–5/month** on Railway for the container, plus your AI provider's API usage. Railway's Hobby plan is $5/month and includes $5 of usage. Light personal use on a small model usually costs a few dollars of API usage, much less than a $20/month chat subscription.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Openclaw | [sahilrupani/openclaw-railway-template](https://github.com/sahilrupani/openclaw-railway-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Public port of the web wrapper. Railway routes the domain here. |
| `ENABLE_WEB_TUI` | false | Turns the terminal-style web interface on or off. |
| `SETUP_PASSWORD` | (secret) | Password for the setup page. No username is needed. |
| `OPENCLAW_STATE_DIR` | /data/.openclaw | Where OpenClaw keeps config, credentials and memory, on the volume. |
| `INTERNAL_GATEWAY_HOST` | 127.0.0.1 | Address the wrapper uses to reach the OpenClaw gateway in the container. |
| `INTERNAL_GATEWAY_PORT` | 18789 | Internal port of the OpenClaw gateway. Not exposed publicly. |
| `OPENCLAW_GATEWAY_TOKEN` | (secret) | Generated gateway token. Paste it into the OpenClaw app to connect. |
| `OPENCLAW_WORKSPACE_DIR` | /data/workspace | Working folder for files the agent creates, on the volume. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, HTML, CSS, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/self-hosted-openclaw)
