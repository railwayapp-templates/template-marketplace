# Deploy Meterdoor Starter – EUR + USDC (x402) on one endpoint on Railway

Express API: humans pay EUR via Stripe, AI agents pay USDC via x402.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/meterdoor-starter-eur-usdc-x402-on-one-e)

## About

Meterdoor Starter is a small Express API with one paid endpoint, GET /api/report. Humans open it in a browser and pay in EUR via Stripe Checkout (test mode). AI agents call it with an x402 client and pay in USDC on Base Sepolia. Without payment it answers 402 Payment Required with both offers.

The template deploys one Node service from github.com/WestLabsAI/meterdoor (starter/express). railway.json sets the start command and the health check /health. You only need one payment method to start: set WALLET (your Base Sepolia receiving address) for USDC via x402, and optionally STRIPE_KEY (sk_test_... or rk_test_...) for EUR via Stripe. ACCESS_SECRET is generated for you. Use a single instance: payment state is kept in memory. The money goes straight to your Stripe account or wallet; Meterdoor does not hold or forward funds.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| meterdoor | [WestLabsAI/meterdoor](https://github.com/WestLabsAI/meterdoor) (branch: main) (root: /starter/express) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `WALLET` | - | Your receiving address on Base Sepolia (USDC via x402) |
| `STRIPE_KEY` | - | Stripe test key sk_test_… or rk_test_… (EUR via Stripe) |
| `ACCESS_SECRET` | (secret) | Signs access tokens after checkout |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** JavaScript

[View on Railway →](https://railway.com/deploy/meterdoor-starter-eur-usdc-x402-on-one-e)
