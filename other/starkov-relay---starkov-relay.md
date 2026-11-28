# Deploy starkov-relay on Railway

Non-custodial execution relay for Starkov bots (Polymarket & Kalshi)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/starkov-relay)

## About

Starkov Relay is a lightweight, zero-dependency Node.js background worker designed to execute live prediction market signals. It enables users of the Starkov MindMap trading engine to automate trades securely on Polymarket (CLOB L2) and Kalshi (v2 REST API) from their own private cloud instance.

Hosting the relay worker on Railway provides a dedicated 24/7 environment that continuously listens to your authenticated Starkov signal queue. Order signing occurs locally inside your container, guaranteeing your private API credentials never leave your infrastructure.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| starkov-relay | [FUTFURY/starkov-relay](https://github.com/FUTFURY/starkov-relay) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `POLY_SECRET` | (secret) | - |
| `POLY_API_KEY` | (secret) | - |
| `KALSHI_API_KEY_ID` | (secret) | - |
| `STARKOV_BOT_TOKEN` | (secret) | Your unique Starkov Bot Token (stk_live_...) generated in your deployment modal |
| `STARKOV_RELAY_URL` | https://starkov-app.vercel.app/api/bots/relay | - |

**Category:** Other · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/starkov-relay)
