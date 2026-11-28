# Deploy Möbius Personal AI OS on Railway

Self-hosted AI agent that builds and runs apps for you, with memory.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mobius-v01-personal-ai-os)

## About

Run Möbius, the open-source personal AI OS, on your own Railway project. You chat with an agent (Claude Code or Codex, on the plan you already have) that builds small apps beside the conversation, runs scheduled tasks, and keeps a memory of how you work. Your login is created before the app goes online.

Möbius is one container: a FastAPI server with an installable web app (PWA), the Claude Code and Codex agent runtimes, a headless browser, an app compiler, cron and a SQLite database. Everything it keeps, from chats and memory to the apps it builds and your provider sign-ins, lives under `/data`. Self-hosting it needs a volume, HTTPS and, above all, a login: upstream lets the first visitor of a fresh instance create the owner account. This community template runs the official image pinned to an exact build, creates the owner from generated credentials before the port opens, and checks readiness through the database and chat writer.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mobius | [baranberkay96/mobius-railway](https://github.com/baranberkay96/mobius-railway) (branch: main) (root: /services/mobius) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port of the Möbius web app and API. Railway's healthcheck and the public domain use it; keep 8000 unless you also change the domain's target port. |
| `DOMAIN` | - | Optional. Your custom domain as a bare host name (e.g. ai.example.com), once it is attached to this service. Empty = the Railway domain. |
| `MOBIUS_AGENT_SUDO` | 1 | 1 (upstream default) gives the agent passwordless root inside the container, e.g. to install packages; 0 removes it. Takes effect on the next deploy. |
| `MOBIUS_OWNER_PASSWORD` | (secret) | Owner password (12+ characters), generated at deploy. Changing it here resets the login on the next deploy and signs out every session; a password changed inside Möbius is kept until this changes. |
| `MOBIUS_OWNER_USERNAME` | (secret) | Owner login name, generated at deploy and created before the app goes online. Random on purpose (failed logins put a cooldown on a username). Change it to rename the login on the next deploy. |
| `MOBIUS_SERVICE_GATEWAY_ORIGIN` | - | Optional. https:// origin of a second custom domain on this service, used only for full web services you opt in (local-services.json). Empty = off. |

## Configuration

- **Healthcheck:** `/api/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** mobius, ai-agent, personal-ai, app-builder, claude-code · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/mobius-v01-personal-ai-os)
