# Deploy Ubuntu + Claude Code on Railway

Claude Code on Ubuntu 26.04 in your browser and over SSH

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-claude-code-on-ubuntu)

## About

Ubuntu + Claude Code gives you Claude Code running on Ubuntu 26.04 LTS, reachable from a browser terminal and over real SSH.

Ubuntu + Claude Code is an MIT-licensed template from onepush-dev that runs Claude Code 2.1.314 on Ubuntu 26.04.1 LTS. Railway handles the container, TLS, restarts and the volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ubuntu | `ghcr.io/onepush-dev/ubuntu-claude-code:26.04-claude2.1.314` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Container timezone. |
| `PORT` | 7681 | Port of the ttyd web terminal behind the public domain (7681). |
| `SSH_PORT` | 2222 | Port sshd listens on; Railway's TCP proxy forwards to it (2222). |
| `TMUX_SESSION` | main | Name of the tmux session shared by browser and SSH, where Claude Code keeps running. |
| `SUDO_NOPASSWD` | true | Let the terminal user run sudo without a password. |
| `TERMINAL_USER` | (secret) | Linux user for browser and SSH logins (default ubuntu). |
| `TERMINAL_TITLE` | Ubuntu + Claude Code | Browser tab title of the web terminal. |
| `TTYD_FONT_SIZE` | 15 | Font size of the browser terminal. |
| `TMUX_AUTO_ATTACH` | true | Attach interactive SSH logins to the shared tmux session. |
| `TTYD_MAX_CLIENTS` | 0 | Max simultaneous browser clients (0 = unlimited). |
| `SSH_PASSWORD_AUTH` | (secret) | Allow SSH password logins; set false for key-only SSH. |
| `TERMINAL_PASSWORD` | (secret) | Login password for the web terminal and SSH, generated per deploy. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 2222
- **Volume:** `/home`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-claude-code-on-ubuntu)
