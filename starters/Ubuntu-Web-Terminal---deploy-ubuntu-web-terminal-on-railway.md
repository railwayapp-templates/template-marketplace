# Deploy Ubuntu Web Terminal on Railway

Ubuntu 26.04 shell in your browser and over SSH, with tmux

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-ubuntu-web-terminal-on-railway)

## About

Ubuntu Web Terminal is a real Ubuntu 26.04 LTS shell you can open in a browser or reach over SSH, with both landing in one shared tmux session.

Ubuntu Web Terminal gives you a real Ubuntu 26.04 LTS shell in two ways: a browser terminal served by ttyd 1.7.7, and OpenSSH through a Railway TCP proxy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ubuntu | `ghcr.io/onepush-dev/ubuntu-web-terminal:26.04-ttyd1.7.7` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Container timezone. |
| `PORT` | 7681 | Port of the ttyd web terminal behind the public domain (7681). |
| `SSH_PORT` | 2222 | Port sshd listens on; Railway's TCP proxy forwards to it (2222). |
| `TMUX_SESSION` | main | Name of the tmux session shared by browser and SSH. |
| `SUDO_NOPASSWD` | true | Let the terminal user run sudo without a password. |
| `TERMINAL_USER` | (secret) | Linux user for browser and SSH logins (default ubuntu). |
| `TERMINAL_TITLE` | Ubuntu 26.04 | Browser tab title of the web terminal. |
| `TTYD_FONT_SIZE` | 15 | Font size of the browser terminal. |
| `TMUX_AUTO_ATTACH` | true | Attach interactive SSH logins to the shared tmux session. |
| `TTYD_MAX_CLIENTS` | 0 | Max simultaneous browser clients (0 = unlimited). |
| `SSH_PASSWORD_AUTH` | (secret) | Allow SSH password logins; set false for key-only SSH. |
| `TERMINAL_PASSWORD` | (secret) | Login password for the web terminal and SSH, generated per deploy. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 2222
- **Volume:** `/home`

**Category:** Starters

[View on Railway →](https://railway.com/deploy/deploy-ubuntu-web-terminal-on-railway)
