# Deploy Claude Code Terminal - Ubuntu 24.04 on Railway

Browser terminal on Ubuntu 24.04 with Claude Code pre-installed.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/claude-code-terminal-ubuntu-2404)

## About

Claude Code Terminal - Ubuntu 24.04 is a password-protected Linux shell that runs in your browser. It boots a full Ubuntu 24.04 root environment with Claude Code, Node.js 22, Python 3, git and the usual build tools already installed, served over HTTPS by ttyd. Open the URL, log in, run `claude`, and start working. No SSH keys, no local install, nothing to configure.

Hosting a browser terminal means three things: running a long-lived container, exposing it over HTTPS behind authentication, and keeping its filesystem across restarts. This template does all three. The image is built from a Dockerfile, ttyd starts with HTTP basic auth using a username and a 20-character password that Railway generates at deploy time, and a volume is mounted at `/root` so your home directory, your git checkouts and your Claude Code login survive redeploys and restarts. Railway terminates TLS and assigns a public domain on its own, so the terminal is reachable the moment the first deploy goes green.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| claude-code-terminal | [Amritasha/ubuntu24-railway](https://github.com/Amritasha/ubuntu24-railway) (root: claude-code) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7681 | Port ttyd listens on. Leave as 7681. |
| `PASSWORD` | (secret) | Terminal login password. Generated for you; change it if you like. |
| `USERNAME` | (secret) | Terminal login username. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root`

**Category:** AI/ML · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/claude-code-terminal-ubuntu-2404)
