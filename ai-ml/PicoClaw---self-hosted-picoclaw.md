# Deploy PicoClaw on Railway

Self-hosted PicoClaw: tiny Go AI assistant for Telegram, Discord and more.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-picoclaw)

## About

![PicoClaw, the tiny personal AI assistant from Sipeed](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/picoclaw.png)

PicoClaw is an ultra-light personal AI assistant from Sipeed, written in Go, with **30,000+ GitHub stars**. Its core runs in about 10–20 MB of RAM and boots in under a second, yet it connects to 30+ AI providers and chat apps like Telegram, Discord, WhatsApp and Slack, with tools for files, scheduling, web search and MCP. This template runs PicoClaw on Railway with a password-protected web dashboard and a persistent volume. ChatGPT Plus and Claude Pro each cost $20/month. PicoClaw on Railway costs about $1–2/month plus the API usage of the model you pick.

---

Personal AI agents are usually heavy. OpenClaw-style gateways need Node.js and hundreds of megabytes of RAM. PicoClaw takes the opposite approach: one Go binary built to run on $10 single-board computers, with the same idea of an assistant you message from your chat apps, which can use tools and run scheduled tasks for you.

On Railway, you get a public HTTPS dashboard, a health check that reads the password store on the volume (so it fails if storage breaks, not just if the process dies), and state that survives every redeploy. Because the footprint is so small, it costs very little to keep online around the clock.

**The dashboard is password-protected from the first second.** Upstream PicoClaw lets the first visitor set the dashboard password, which is risky on a public URL. This template generates `PICOCLAW_DASHBOARD_PASSWORD` at deploy time and seeds it before anything is served. Copy it from the Variables tab. If you change it later in the UI, your new password survives redeploys.

**Early-stage software.** Sipeed describes PicoClaw as early development, not yet recommended for production before v1.0. It's great for personal use; keep API keys scoped and don't connect it to anything critical.

Typical cost: **~$1–2/month** on Railway, plus model API usage, which is usually a few dollars a month for light personal use on a small model. A ChatGPT Plus subscription is $20/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| picoclaw | [gridalpha/picoclaw-railway](https://github.com/gridalpha/picoclaw-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Dashboard port, health-checked by Railway |
| `PICOCLAW_HOME` | /data/picoclaw | All state, one level below the mount |
| `PICOCLAW_DASHBOARD_PASSWORD` | (secret) | Web UI password, min 8 chars |

## Configuration

- **Healthcheck:** `/api/auth/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/self-hosted-picoclaw)
