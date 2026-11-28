# Deploy OpenMausBot on Railway

Always-on AI bot team on your Claude and ChatGPT plans.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmausbot-2)

## About

OpenMausBot is an open-source chat app where every contact is an AI agent. Each bot runs a real Claude Code or Codex agent with its own model, memory, tools, browser and connected apps. This template runs the official server always-on behind an HTTPS edge, with every chat, login and workspace stored on a Railway volume.

![OpenMausBot](https://raw.githubusercontent.com/milind-soni/OpenMausBot/main/docs/screenshots/hero.png)

OpenMausBot runs as one service: a small harness server owns each agent process, serves the web app and API, and keeps transcripts, routines and webhook state in `/data`. Agents work as ordinary processes inside the container, using the Claude Code and Codex CLIs baked into the image and your own subscriptions or API keys. A bundled Chrome gives each bot an isolated browser session. Caddy runs in the same container as the only public listener, keeps OpenMausBot on loopback, forwards the real client address and streams events without buffering. Sign-in uses OpenMausBot's own email allow-list; no separate identity provider or database is required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openmausbot | [codestorm-official/openmausbot](https://github.com/codestorm-official/openmausbot) | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `OMB_PUBLIC_URL` | Required. Public origin used in pairing links and email sign-in messages. |
| `OMB_SIGNIN_EMAILS` | Required. Fill with the admin email allowed to sign in at /pair; a one-time code is sent by OpenMausBot's account service. |
| `OMB_WEBHOOK_PUBLIC_URL` | Required. Base URL printed for /hooks webhook endpoints. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/openmausbot-2)
