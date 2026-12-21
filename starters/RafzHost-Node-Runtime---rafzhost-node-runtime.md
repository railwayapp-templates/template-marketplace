# Deploy RafzHost Node Runtime on Railway

Ubuntu 24.04 + Node LTS + PM2. Set ACCESS_KEY.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rafzhost-node-runtime)

## About

Lightweight **Ubuntu 24.04 + Node.js LTS + PM2** base for Railway. Fast deploy for long-running Node processes.

![RafzHost](https://img101.pixhost.cc/images/77/546441106_skyzopedia.jpg)

Clean Ubuntu 24.04 image with Node.js LTS, npm and PM2. Built for bots, workers, and small Node services that need a persistent process manager.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RafzHost Node Runtime | [Rafflie-CH/rafzhost-ubuntu](https://github.com/Rafflie-CH/rafzhost-ubuntu) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOSTNAME` | By-rafz | optional |
| `ACCESS_KEY` | - | required |

## Configuration

- **Start command:** `/usr/local/bin/entrypoint.sh`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/rafzhost-node-runtime)
