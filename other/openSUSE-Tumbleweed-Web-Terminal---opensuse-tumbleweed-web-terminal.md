# Deploy openSUSE Tumbleweed Web Terminal on Railway

openSUSE Tumbleweed Linux terminal in your browser, password protected

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opensuse-tumbleweed-web-terminal)

## About

A openSUSE Tumbleweed terminal that runs in the cloud and opens in any browser. Sign in with a password and get a full bash shell with sudo, a persistent home folder and a tmux session that keeps running when you close the tab. No SSH client or keys needed.

The template builds `opensuse/Dockerfile` from the open source repo github.com/nerminsabanovic31/railway-web-terminals on top of the official `opensuse/tumbleweed` image. [ttyd](https://github.com/tsl0922/ttyd) serves a full shell over Railway's HTTPS domain, protected by HTTP basic auth with `USERNAME` and a generated `PASSWORD` that you copy from the service Variables. The shell runs inside tmux, so closing the tab never kills your work, and the home folder lives on a volume at `/data`, so files survive restarts and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openSUSE Tumbleweed Terminal | [nerminsabanovic31/railway-web-terminals](https://github.com/nerminsabanovic31/railway-web-terminals) (root: opensuse) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone, for example Europe/Berlin or America/New_York. |
| `PORT` | 7681 | Web port of the terminal. Railway routes your domain here. Do not change. |
| `PASSWORD` | (secret) | Login password for the web terminal. Generated for you; copy it from Variables after deploy. |
| `USERNAME` | (secret) | Login name for the web terminal. It is also your Linux user. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile, Python

[View on Railway →](https://railway.com/deploy/opensuse-tumbleweed-web-terminal)
