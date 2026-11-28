# Deploy Debian rclone on Railway

Sync and back up cloud storage from a persistent Debian box

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-debian-with-rclone-cloud-sync)

## About

This template deploys a persistent Debian 12 box for running rclone against S3, Google Drive or Backblaze B2. Long transfers can run in a shared tmux session.

rclone is open-source software, so the code is yours to inspect and run, and this template gives you a Debian 12 (bookworm) box where it lives.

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

[View on Railway →](https://railway.com/deploy/deploy-debian-with-rclone-cloud-sync)
