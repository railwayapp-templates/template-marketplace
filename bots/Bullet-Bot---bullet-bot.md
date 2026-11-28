# Deploy Bullet Bot on Railway

A trading bot for Bullet you own with your wallet and run from Claude.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bullet-bot)

## About

Bullet Bot is a trading bot for the Bullet perpetuals exchange. You own it with your Solana wallet: only that wallet can take it live, raise its limits or approve changes. Run it from Claude over MCP, its API, or its page.

This template runs the published bot image with everything it needs, and asks for nothing. On first start the bot has no owner and prints a one-time claim link in its logs; the first wallet to sign in through that link becomes the owner (Claude's Deploy with Claude guide does this for you). To fix the owner up front instead, set `BB_ALLOWED_WALLETS` to your Solana wallet address.

Railway attaches a volume at `/data`, where the bot keeps its trading key and state (daily loss stop, config history, approvals), so redeploys keep the same bot address. A public domain serves the bot's page, its API, the signing page and the MCP endpoint, and Railway checks `/health` before every deploy goes live. On a stop or redeploy the bot gets 30 seconds to cancel its orders and close positions, and two copies never run at once.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Bullet Bot Development | `ghcr.io/bulletxyz/bullet-bots:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3030 | The port the bot listens on. Keep 3030: the public domain points here. |
| `BB_ALLOWED_WALLETS` | - | Optional. Your Solana wallet address, to fix the owner up front. Leave empty to claim the bot with the link in its logs (Claude does this for you). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/bullet-bot)
