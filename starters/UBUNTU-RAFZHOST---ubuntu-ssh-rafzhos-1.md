# Deploy UBUNTU RAFZHOST on Railway

Ubuntu 24.04+ Node22 + PM2. container. Need ROOT_PASSWORD.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-ssh-rafzhos-1)

## About

Ultra-light **Ubuntu 24.04 Terminal server** for Railway. Root access, Node.js 22 + PM2, neofetch. Fast deploy, minimal image.

![RafzHost](https://img101.pixhost.cc/images/77/546441106_skyzopedia.jpg)

Clean Ubuntu 24.04, root login, optional secondary user, Node.js 22, PM2 and neofetch. Ideal for bots, scripts, or a lightweight remote shell on Railway.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rafzhost-ubuntu-ssh | [Rafflie-CH/rafzhost-ubuntu](https://github.com/Rafflie-CH/rafzhost-ubuntu) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOSTNAME` | myvps-rafz | Optional custom hostname |
| `SSH_PASSWORD` | (secret) | Password for optional secondary user |
| `SSH_USERNAME` | (secret) | Optional secondary user (set together with SSH_PASSWORD) |
| `ROOT_PASSWORD` | (secret) | Mandatory root password. Container will not start without it. |
| `AUTHORIZED_KEYS` | - | SSH public key(s) for root key-based login |

## Configuration

- **TCP Proxies:** 22

**Category:** Starters · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/ubuntu-ssh-rafzhos-1)
