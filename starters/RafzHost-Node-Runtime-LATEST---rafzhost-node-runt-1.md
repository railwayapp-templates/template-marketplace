# Deploy RafzHost Node Runtime LATEST on Railway

Ubuntu 24.04 + Node LTS + PM2.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rafzhost-node-runt-1)

## About

Lightweight **Ubuntu 24.04 + Node.js LTS + PM2** base for Railway. Fast deploy, minimal image, ready for long-running Node processes.

![RafzHost](https://img101.pixhost.cc/images/77/546441106_skyzopedia.jpg)

Clean Ubuntu 24.04 image with Node.js LTS, npm and PM2 preinstalled. Ideal for bots, workers, and small Node services that need a persistent process manager.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RafzHost Node Runtime LATEST | [Rafflie-CH/rafzhost-ubuntu](https://github.com/Rafflie-CH/rafzhost-ubuntu) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOSTNAME` | rafz-vps | Optional custom hostname |
| `SSH_PASSWORD` | (secret) | Password for optional secondary user |
| `SSH_USERNAME` | (secret) | Optional secondary user (set together with SSH_PASSWORD). Do not use "root". |
| `ROOT_PASSWORD` | (secret) | Mandatory root password. Container will not start without it. (REQUIRED) |
| `AUTHORIZED_KEYS` | - | SSH public key(s) for root key-based login |

## Configuration

- **Healthcheck:** `/health`
- **TCP Proxies:** 22

**Category:** Starters · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/rafzhost-node-runt-1)
