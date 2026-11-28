# Deploy Ubuntu 24.04 Terminal on Railway

Browser-based Ubuntu 24.04 terminal with persistent storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-2404-terminal-jun26)

## About

**Ubuntu 24.04 Terminal** gives you a full **browser-accessible bash shell** running on **Ubuntu 24.04 LTS (Noble Numbat)** — no SSH client, no local setup, no configuration needed. Files and packages you install persist across restarts thanks to a built-in volume mounted at `/root`. Just open the URL, enter your credentials, and you're in a live Linux terminal from anywhere.

Hosting Ubuntu 24.04 Terminal on Railway spins up an **Ubuntu 24.04 LTS Docker container** with a **ttyd web terminal** exposed over HTTP. Railway handles the HTTPS proxy, domain, and container lifecycle automatically. A **persistent volume** is mounted at `/root`, meaning anything you install or create survives redeploys. You simply set your username and password, deploy, and access your terminal via the Railway-provided URL. The container comes pre-installed with a full set of commonly used CLI tools, making it ready for immediate use without any additional setup.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ubuntu24-railway | [Amritasha/ubuntu24-railway](https://github.com/Amritasha/ubuntu24-railway) | Web service |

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

[View on Railway →](https://railway.com/deploy/ubuntu-2404-terminal-jun26)
