# Deploy kwant on Railway

Your own team of AI bots with handoffs, approvals and routines

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kwant)

## About

kwant is your own team of AI bots in one self-hosted binary: spaces and chats, bots that hand work to each other, approvals before risky steps, routines on a schedule and a verified-task receipt when a check passes. It runs on API keys (OpenAI, Anthropic, OpenRouter, Ollama and more) or on the Claude Code, Codex and Grok CLIs.

This template runs the released kwant server image (`ghcr.io/alexsergivan/kwnt`, through the project's own `docker/render.Dockerfile`) with a Railway volume on `/data` for its SQLite database, files and memory, plus a private Chromium service that gives the bots a shared browser. The kwant service is the only one with a public domain; the browser is reachable only over Railway's private network. A sign-in token is generated at deploy time: copy `KWNT_API_TOKEN` from the kwant service's Variables tab and paste it on the sign-in screen. Then add an account (an API key) in Settings and start a team.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| browser | [alexsergivan/kwant](https://github.com/alexsergivan/kwant) (branch: main) (root: /docker) | Worker |
| kwant | [alexsergivan/kwant](https://github.com/alexsergivan/kwant) (branch: main) (root: /docker) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8799 | Port kwant listens on. |
| `KWNT_DATA_DIR` | /data | Where kwant keeps its database, files and memory (on the volume). |
| `KWNT_API_TOKEN` | (secret) | Sign-in token: copy it and paste it on kwant's sign-in screen. |
| `KWNT_SIGNIN_HINT` | Use the token Railway generated for kwant: open the kwant service's Variables tab on Railway and copy KWNT_API_TOKEN. | Hint shown on the sign-in screen. |
| `KWNT_ALLOWED_ORIGINS` | - | Public HTTPS address allowed to use the web app. |
| `KWNT_BROWSER_CDP_URL` | - | Private Chromium the bots use for web browsing. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Rust, TypeScript, JavaScript, HTML, Python, CSS, Shell, Dockerfile, Ruby, Makefile

[View on Railway →](https://railway.com/deploy/kwant)
