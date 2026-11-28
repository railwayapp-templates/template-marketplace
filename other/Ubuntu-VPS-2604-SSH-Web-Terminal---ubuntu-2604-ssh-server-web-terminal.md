# Deploy Ubuntu VPS (26.04, SSH + Web Terminal) on Railway

Ubuntu 26.04 Linux VPS: SSH, sudo and a browser terminal, persistent home

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-2604-ssh-server-web-terminal)

## About

A Ubuntu 26.04 LTS server you can reach two ways: over SSH through a Railway TCP proxy, or in any browser through a password-protected web terminal. Both use the same login with sudo, a persistent home folder and a tmux session that keeps running after you disconnect.

The template builds `ubuntu-26.04-ssh/Dockerfile` from the open source repo github.com/nerminsabanovic31/railway-web-terminals on top of the official `ubuntu:26.04` image. [ttyd](https://github.com/tsl0922/ttyd) serves a full shell over Railway's HTTPS domain, protected by HTTP basic auth with `USERNAME` and a generated `PASSWORD` that you copy from the service Variables. The shell runs inside tmux, so closing the tab never kills your work, and the home folder lives on a volume at `/data`, so files survive restarts and redeploys. The template also runs OpenSSH on port 22 behind a Railway TCP proxy, so you can connect with any SSH client, VS Code Remote SSH, scp or rsync using the same login. Root login is disabled, and the SSH host keys are kept on the volume so your client never sees a changed key after a redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ubuntu 26.04 SSH Server | [nerminsabanovic31/railway-web-terminals](https://github.com/nerminsabanovic31/railway-web-terminals) (root: ubuntu-26.04-ssh) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone, for example Europe/Berlin or America/New_York. |
| `PORT` | 7681 | Web port of the terminal. Railway routes your domain here. Do not change. |
| `PASSWORD` | (secret) | Login password for the web terminal and SSH. Generated for you; copy it from Variables after deploy. |
| `USERNAME` | (secret) | Login name for the web terminal. It is also your Linux user. |
| `AUTHORIZED_KEYS` | - | Optional SSH public keys, one per line, for key login as USERNAME. |
| `SSH_PASSWORD_LOGIN` | (secret) | Set to no to allow SSH key login only. Leave at yes to log in with PASSWORD. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile, Python

[View on Railway →](https://railway.com/deploy/ubuntu-2604-ssh-server-web-terminal)
