# Deploy Ubuntu 26.04 Web Terminal (Browser Shell) on Railway

Persistent Ubuntu 26.04 LTS shell in your browser, password-protected.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-2604-web-terminal-browser-shell)

## About

An Ubuntu 26.04 LTS (Resolute Raccoon) shell that opens in any browser. You work as the user `ubuntu` with sudo, inside tmux, so sessions and long-running jobs survive closed tabs. A generated password protects the login, and your home directory sits on a persistent volume. Git, Python, Node.js 24, build tools and everyday CLI utilities come preinstalled.

A web terminal needs a long-running Linux container, a terminal server, real authentication in front of it, TLS, and storage that outlives rebuilds. This community template builds on the official `ubuntu` image from Docker Hub, pinned by dated tag and digest, and serves the shell with ttyd. nginx stands in front of ttyd and checks a password that Railway generates at deploy, so the login never shows up in logs. `/home` is a Railway volume, Railway's edge provides HTTPS, and the container restarts automatically if it stops.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Terminal | [baranberkay96/ubuntu-terminal-railway](https://github.com/baranberkay96/ubuntu-terminal-railway) (branch: main) (root: /services/terminal) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone of the shell, e.g. Europe/Istanbul. |
| `PORT` | 8080 | Port of the auth proxy (nginx). The public domain and healthcheck use it. ttyd stays on 127.0.0.1:7681. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). 12-256 chars; a shorter or empty one locks the login. |
| `USERNAME` | (secret) | Browser login name (letters, digits, . _ -). The Linux account is always 'ubuntu', with sudo. |
| `TERMINAL_TMUX` | true | true: each tab attaches to a tmux session that survives closed tabs and reconnects. false: a new bash per tab. |
| `TERMINAL_FONT_SIZE` | 15 | Font size of the browser terminal (8-40). |
| `UBUNTU_EXTRA_PACKAGES` | - | Optional. Extra Ubuntu packages baked into the image at build, e.g. golang-go postgresql-client. Changing it rebuilds. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home`

**Category:** Other · **Tags:** ubuntu, terminal, web-terminal, linux, shell · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/ubuntu-2604-web-terminal-browser-shell)
