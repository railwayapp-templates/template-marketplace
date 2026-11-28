# Deploy hip4-mm-runner-template on Railway

Self-hosted Hyperliquid HIP-4 market maker runner for hip4.ag.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hip4-mm-runner-template)

## About

Deploy a self-hosted Hyperliquid HIP-4 market maker runner for [hip4.ag/mm](https://hip4.ag/mm) on your own Railway account. The runner uses a Hyperliquid Agent API key (trade/cancel only, never withdraws) and connects directly to Hyperliquid with built-in pre-game exit rails, loss stops, and a dead man's switch.

This runner places resting post-only bids behind the best bid on Hyperliquid HIP-4 outcome markets using the settings you choose on [hip4.ag/mm](https://hip4.ag/mm). All keys and state stay inside your own Railway service and mounted `/data` volume — hip4.ag never holds or sees your agent private key. For lowest latency to Hyperliquid's matching engine in Tokyo, deploy in **Asia-Southeast (Singapore)** and isolate risk with a dedicated Hyperliquid subaccount (`MM_TARGET`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hip4-mm-runner | `ghcr.io/hip4-ag/mm-runner:latest` | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/hip4-mm-runner-template)
