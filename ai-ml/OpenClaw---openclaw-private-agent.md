# Deploy OpenClaw on Railway

OpenClaw [Nov'26]: private AI agent for ~$1/month. No ChatGPT subscription

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-private-agent)

## About

![OpenClaw AI Agent](https://opengraph.githubassets.com/027231e34679f13d043884e2d69bd69e052e500e3bf7b5b03c72101eda21b724/openclaw/openclaw)

OpenClaw (formerly Clawdbot and Moltbot) is the open-source AI agent with 328k+ GitHub stars
that goes beyond chat — it browses the web, manages files, runs commands, handles email, and
works autonomously on your behalf, accessible from WhatsApp, Telegram, Discord, Slack, iMessage,
and 20+ other messaging platforms.

**Self-host a personal AI agent for ~$1–3/month** — compared to $20/month for ChatGPT Plus,
$20/month for Claude Pro, or Manus AI which is cloud-only with no self-host option. Full data
ownership. No usage caps. No subscription.

---

Running OpenClaw in production means keeping a persistent Node.js gateway alive 24/7, managing
secure credentials for your LLM provider and messaging platforms, handling HTTPS termination, and
ensuring config and memory survive redeploys. Without a managed host, you're looking at VPS
setup, Nginx config, SSL certificates, process managers, and manual Docker maintenance.

Railway handles all of it. This template mounts a **5 GB persistent volume** at `/data`,
provisions the gateway with automatic HTTPS, and injects secrets as environment variables.
OpenClaw's memory, channel auth, and workspace survive every redeploy without manual
intervention. The browser-based `/setup` wizard configures everything after deploy — no SSH,
no terminal, no config files.

Typical cost: **~$1–3/month** on Railway's Hobby plan. ChatGPT Plus costs $20/month. Claude
Pro costs $20/month. Manus AI is cloud-only with no self-host option. OpenClaw on Railway
gives you an autonomous AI agent at a fraction of the cost with full data ownership.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Openclaw | [sahilrupani/openclaw-railway-template](https://github.com/sahilrupani/openclaw-railway-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the OpenClaw web app listens on; Railway's domain routes here. Leave it at 8080. |
| `ENABLE_WEB_TUI` | false | Set to true to turn on the browser terminal at /tui. It stays off by default for safety. |
| `SETUP_PASSWORD` | (secret) | Your own strong password for the /setup wizard and dashboard. There is no username. |
| `OPENCLAW_STATE_DIR` | /data/.openclaw | Where OpenClaw keeps its config, credentials and chat history, on the /data volume. |
| `INTERNAL_GATEWAY_HOST` | 127.0.0.1 | Address of OpenClaw's gateway inside the container. Leave it at 127.0.0.1. |
| `INTERNAL_GATEWAY_PORT` | 18789 | Port of OpenClaw's gateway inside the container. Leave it at 18789. |
| `OPENCLAW_GATEWAY_TOKEN` | (secret) | Generated secret that lets the web app talk to OpenClaw's internal gateway. Keep it private and don't change it. |
| `OPENCLAW_WORKSPACE_DIR` | /data/workspace | Folder for the agent's workspace files, on the /data volume so they survive redeploys. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, HTML, CSS, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/openclaw-private-agent)
