# Deploy Debian 12 Web Terminal on Railway

Debian 12 shell in your browser and over SSH, with tmux

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-debian-12-web-terminal)

## About

Debian 12 Web Terminal gives you a bookworm shell in your browser or over real OpenSSH, with both sharing one tmux session.

This template runs a Debian 12 bookworm box with ttyd 1.7.7 for the browser and OpenSSH on port 2222 through a Railway TCP proxy.

Railway handles the public HTTPS domain, the SSH TCP proxy, the volume, and restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Debian | `ghcr.io/onepush-dev/debian-web-terminal:12-ttyd1.7.7` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Container timezone. |
| `PORT` | 7681 | Port of the ttyd web terminal behind the public domain (7681). |
| `SSH_PORT` | 2222 | Port sshd listens on; Railway's TCP proxy forwards to it (2222). |
| `TMUX_SESSION` | main | Name of the tmux session shared by browser and SSH. |
| `SUDO_NOPASSWD` | true | Let the terminal user run sudo without a password. |
| `TERMINAL_USER` | (secret) | Linux user for browser and SSH logins (default debian). |
| `TERMINAL_TITLE` | Debian 12 | Browser tab title of the web terminal. |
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

[View on Railway →](https://railway.com/deploy/deploy-debian-12-web-terminal)
