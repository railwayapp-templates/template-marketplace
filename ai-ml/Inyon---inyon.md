# Deploy Inyon on Railway

Steer Claude Code, Codex and Gemini CLI agents in tmux from your phone

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/inyon)

## About

[Inyon](https://github.com/Abhash-Chakraborty/inyon) lets you watch, answer and steer the coding agents running in tmux on your machines, from your phone or any browser. It reads Claude Code, Codex, Gemini CLI, OpenCode, GitHub Copilot and Antigravity CLI sessions as chats, puts their permission prompts on buttons, and types your replies back into the real terminal.

Inyon needs a hub: one always-on process that serves the web app, keeps your machines connected and sends notifications. This template runs that hub on Railway, so you get it at a public HTTPS address with nothing to install at home.

The hub is also a machine in its own right. Its container has tmux, git and ssh, and a persistent home folder, so you can install Claude Code or Codex on it from the browser and run agents in the cloud. Laptops and servers join it by running one command; they connect out to the hub, so nothing on them needs an open port.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| inyon | `ghcr.io/hmseeb/inyon-railway:0.26.1-r1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Caddy listens on and the public domain targets. The hub itself stays on 127.0.0.1:4777. |
| `INYON_HUB_NAME` | Railway | Name phones and the app show for this hub. |
| `INYON_PASSWORD` | (secret) | Your sign-in password, generated per deploy. Edit it here and redeploy to change it (8 or more characters; everyone is signed out). |
| `INYON_ALLOWED_HOSTS` | - | Host names the hub answers to (DNS rebinding guard). Add your custom domain here, comma-separated. |

## Configuration

- **Healthcheck:** `/api/session`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/inyon)
