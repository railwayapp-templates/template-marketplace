# Deploy pixan-agent on Railway

Claude Code-based 24/7 personal agent in 247 Bash LOC: Telegram, container

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pixan-agent)

## About

Pixan agent is a Claude Code-based 24/7 personal agent on Telegram, in one container, using only official components: the Claude Code harness, the official Telegram channel plugin and a managed policy file. It has memory, scheduled jobs, groups and fellow agents, within 247 lines of Bash. Open source, Apache-2.0.

Pixan agent runs as one service with a volume at `/data`, where it keeps its memory, settings, jobs and installed tools across restarts and redeploys. Railway builds the image from the repository's Dockerfile, which installs Claude Code with Anthropic's official installer during your own build. You paste three values (your Claude key, your Telegram id and a new Telegram bot token), deploy, and message your bot; the first build takes several minutes. One click is left to you after deploying, because a template cannot set it: in the service's Settings, under Deploy, switch **Enable Serverless** on and redeploy. The agent then sleeps when idle and costs almost nothing until your next message; without it, it works but is billed around the clock. The plugin answers `/start` with pairing instructions: ignore them, the owner needs no pairing. The service restarts on its own if the agent stops, and a watchdog tells you on Telegram if the channel dies or a message goes unanswered.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agent-kernel | [pixan-ai/agent-kernel](https://github.com/pixan-ai/agent-kernel) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | America/Mexico_City | Your time zone, for scheduled jobs. |
| `CLAUDE_KEY` | - | Step 1 of 3. Your Claude key, either kind. For a personal agent on your Claude Pro or Max subscription: install Claude Code on your computer (code.claude.com/docs/en/setup), run claude setup-token and paste the token it prints (it starts with sk-ant-oat01-). For an agent that serves groups or clients, billed per use: console.anthropic.com → API Keys → Create Key (it starts with sk-ant-api03-). To switch later, replace it and redeploy. |
| `OWNER_TELEGRAM_ID` | - | Step 2 of 3. Your numeric Telegram id, not your @username: in Telegram open @userinfobot, press Start, and copy the number after "Id". Only you can talk to the agent at first. |
| `IDLE_SLEEP_MINUTES` | 3 | Minutes without messages before the agent sleeps and stops costing. After deploying, switch Enable Serverless on in the service's Settings, or it sleeps but is still billed. Empty = always on |
| `TELEGRAM_BOT_TOKEN` | (secret) | Step 3 of 3. In Telegram open @BotFather, send /newbot, choose a name and a username ending in "bot", and copy the token with the copy button (it looks like 123456789:AAH…). Use a new bot that nothing else polls. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/pixan-agent)
