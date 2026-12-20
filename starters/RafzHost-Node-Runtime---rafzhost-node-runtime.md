# Deploy RafzHost Node Runtime on Railway

Ubuntu 24.04 + Node LTS + PM2. Set ACCESS_KEY.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rafzhost-node-runtime)

## About

Lightweight **Ubuntu 24.04 + Node.js LTS + PM2** base for Railway. Fast deploy, minimal image, ready for long-running Node processes.

![RafzHost](https://img101.pixhost.cc/images/77/546441106_skyzopedia.jpg)

Clean Ubuntu 24.04 image with Node.js LTS, npm and PM2 preinstalled. Ideal for bots, workers, and small Node services that need a persistent process manager.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RafzHost Node Runtime | [Rafflie-CH/rafzhost-ubuntu](https://github.com/Rafflie-CH/rafzhost-ubuntu) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_PASS` | - | optional |
| `APP_USER` | (secret) | optional secondary user |
| `HOSTNAME` | By-rafz | optional |
| `AUTH_KEYS` | (secret) | optional public keys |
| `ACCESS_KEY` | - | required |

## Configuration

- **Start command:** `/usr/local/bin/entrypoint.sh`
- **Healthcheck:** `/health`

**Category:** Starters · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/rafzhost-node-runtime)
