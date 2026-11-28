# Deploy Alpine Terminal on Railway

Alpine Linux browser terminal — password-protected, persistent /root.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/alpine-terminal)

## About

Alpine Terminal is a browser-accessible Alpine Linux shell running on Railway via [ttyd](https://github.com/tsl0922/ttyd). Access a full Linux environment from any browser — no local setup required. Comes with essential dev tools pre-installed, password-protected access, and persistent storage at `/root` that survives restarts.

Hosting Alpine Terminal on Railway means spinning up a minimal Alpine 3.19 container with a browser-based terminal exposed via ttyd. Railway handles the build, networking, and SSL automatically. You provide a username and password, and Railway injects the `PORT` env var for ttyd to bind to. A persistent volume is mounted at `/root` so your files survive restarts. The entire image builds in under 30 seconds due to Alpine's minimal footprint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| alpine-railway | [Amritasha/alpine-railway](https://github.com/Amritasha/alpine-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7681 | Port the ttyd web terminal listens on. Matches the service HTTP port. |
| `PASSWORD` | (secret) | Password for the web terminal, generated once at deploy. Find it under this service’s Variables tab after deploying. |
| `USERNAME` | (secret) | Username for the web terminal login. Change it if you prefer something other than root. |
| `INSTALL_CLAUDE_CODE` | false | Set to true to install Claude Code into the terminal on first boot. Off by default; it needs a Claude Pro/Max/Team account or a funded ANTHROPIC_API_KEY. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root`

**Category:** Starters · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/alpine-terminal)
