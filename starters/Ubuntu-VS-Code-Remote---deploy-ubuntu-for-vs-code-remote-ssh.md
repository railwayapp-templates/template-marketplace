# Deploy Ubuntu VS Code Remote on Railway

Open VS Code Remote-SSH sessions on a persistent Ubuntu box

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-ubuntu-for-vs-code-remote-ssh)

## About

This template gives you a persistent Ubuntu 26.04 box on Railway that desktop VS Code reaches through Remote-SSH and the Railway TCP proxy.

This template runs one Ubuntu 26.04 service with sshd on port 2222, reached through a Railway TCP proxy host and random port, plus a ttyd web terminal on port 7681.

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

[View on Railway →](https://railway.com/deploy/deploy-ubuntu-for-vs-code-remote-ssh)
