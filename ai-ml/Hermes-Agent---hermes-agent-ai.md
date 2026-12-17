# Deploy Hermes Agent on Railway

Run Hermes Agent 24/7 in the cloud: Web App, MCP, Backup & Restore & more.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-ai)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-ai?referralCode=QXdhdr)

**Hermes Agent** is the open-source, self-improving AI agent by Nous Research. It remembers what it learns, writes its own skills, and works from its web app or from Telegram, Discord, Slack, WhatsApp and more. Deploy Hermes Agent on Railway in one click and run it 24/7, with your data on a persistent volume, one sign-in for everything, and an automatic backup before every update.

![Hermes Agent web app running on Railway: chat list and an answer with a trip plan](https://res.cloudinary.com/asset-cloudinary/image/upload/f_auto,q_auto,w_1600/v1797431102/01-hermes-webapp-chat_iakhpt.png)

| At a glance | |
|---|---|
| **Deploys** | Hermes Agent v1.0.3 (MIT) by Nous Research: one service with a volume at `/data` |
| **Needs** | Railway's Hobby plan or higher (about 1 GB of RAM) |
| **Costs** | About $6–10 a month on Railway, plus your AI provider |
| **Maintained by** | Heimdall: a community template, not affiliated with Nous Research. Updated December 2026 |

Hermes Agent is a long-running program: it must stay online for your bots and scheduled tasks, keep its memory and skills on storage that survives restarts, and keep its web app private. This template handles that:

- **One sign-in** protects Hermes' web app and Railway setup. Hermes is never exposed directly.
- **Railway setup** at `/setup`: status, Start/Stop/Restart and logs, even when Hermes is down.
- **People**: approve or remove who can message your bots.
- **Backups** on the volume: yours, an automatic one before each update, and a safety copy before each restore.
- **Automatic restarts** if Hermes crashes.

![Railway setup for Hermes Agent: status, AI providers, chat apps, disk space and backups](https://res.cloudinary.com/asset-cloudinary/image/upload/f_auto,q_auto,w_1600/v1797431101/05-railway-setup-home_gpt76c.png)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hermes Agent | [praveen-ks-2001/hermes-agent-template](https://github.com/praveen-ks-2001/hermes-agent-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8642 | HTTP server listening port |
| `ADMIN_PASSWORD` | (secret) | Create admin login password credential |
| `ADMIN_USERNAME` | (secret) | Create admin login username credential |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, HTML, Dockerfile, Shell, JavaScript

[View on Railway →](https://railway.com/deploy/hermes-agent-ai)
