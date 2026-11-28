# Deploy OpenMausBot AI Bot Team Chat on Railway

Chat with your own team of AI agents, each with its own model and tools.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmausbot-v01-ai-bot-team-chat)

## About

OpenMausBot is an open-source chat app where every contact is an AI agent: Claude Code or Codex with its own personality, model, tools and connected apps. This template runs OpenMausBot v0.1.134 as an always-on server on Railway, behind a login that exists before the app goes online.

OpenMausBot is one server process: it serves the web app, runs each bot's agent CLI, keeps transcripts, routines and webhooks, and gives bots a headless browser. It only listens on loopback and its login is pairing, a one-time code made on the server itself. This community template uses the official image unchanged, adds the Claude Code and Codex CLIs, and puts Caddy in front as the public edge. A small owner sign-in page turns a generated password into a pairing code, so you never need a terminal to get in. Everything is stored on a volume at `/data`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenMausBot | [baranberkay96/openmausbot-railway](https://github.com/baranberkay96/openmausbot-railway) (branch: main) (root: /services/openmausbot) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the public edge (Caddy) in front of OpenMausBot. Railway's healthcheck and the domain use it; keep 8080. |
| `BOX_TOKEN` | (secret) | Optional. Boat (boat.dev) API key that gives bots their own cloud Linux computer (paid after Boat's trial). You can also paste it later in Settings. |
| `OMB_PUBLIC_URL` | - | Public HTTPS address used in pairing and webhook links. Change it to https://{your-domain} after attaching a custom domain. |
| `COMPOSIO_API_KEY` | (secret) | Optional. Composio project key (ak_...) for connected apps such as Gmail, Slack or GitHub. You can also paste it later in Settings. |
| `OPENMAUSBOT_OWNER_PASSWORD` | (secret) | Owner password for {your-domain}/railway/sign-in, generated at deploy (12+ characters). Signing in pairs that browser with full access. Empty turns the page off. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** openmausbot, ai-agents, multi-agent, claude-code, codex · **Languages:** JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/openmausbot-v01-ai-bot-team-chat)
