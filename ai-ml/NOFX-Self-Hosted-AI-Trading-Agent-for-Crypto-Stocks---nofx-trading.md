# Deploy NOFX | Self-Hosted AI Trading Agent for Crypto & Stocks on Railway

NOFX AI trading agent: LLM strategies on Binance, Hyperliquid & more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nofx-trading)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/nofx-trading?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=nofx-trading)

[NOFX](https://github.com/NoFxAiOS/nofx) is an open-source AI trading system you run yourself. You connect an exchange and an AI model, pick or write a strategy, and LLM "traders" (DeepSeek, Qwen, Claude, GPT, Gemini, Grok, Kimi and others) read the market and place trades on Binance, Bybit, OKX, Bitget, Hyperliquid, Aster and more, with a web dashboard for positions, decisions and performance. This template runs it as one service with its data on a volume and your account claimed on first boot.

One service: the NOFX backend and its web UI behind one domain, with SQLite on a volume at `/app/data`.

NOFX is a single-user system: whoever registers first owns it, and every exchange and AI key saved after that. On a public domain that could be a stranger. This template creates your account from `NOFX_ADMIN_EMAIL` and `NOFX_ADMIN_PASSWORD` before the domain starts answering, so registration is closed by the time anyone can reach it.

It also fixes two things that bite a plain deploy: the encryption keys that protect your saved exchange and AI keys stay the same across restarts (`DATA_ENCRYPTION_KEY` as a variable, the RSA key kept on the volume), and the healthcheck asks the backend itself, so Railway restarts NOFX if the trading engine dies instead of reporting it healthy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NOFX | [two-workspaces/nofx](https://github.com/two-workspaces/nofx) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for logs and trade history, e.g. Europe/Berlin |
| `PORT` | 8080 | Port the web UI listens on - leave as is |
| `JWT_SECRET` | (secret) | Signs login tokens - auto-generated |
| `NOFX_ADMIN_EMAIL` | - | Login email for the single NOFX account, created on first boot so nobody else can register first |
| `DATA_ENCRYPTION_KEY` | - | Encrypts the exchange and AI keys you save - auto-generated; never change it or saved keys stop decrypting |
| `NOFX_ADMIN_PASSWORD` | (secret) | Login password, set on first boot only - copy it from here to log in |
| `CORS_ALLOWED_ORIGINS` | - | Origins allowed to call the API - add your custom domain here if you set one |
| `TRANSPORT_ENCRYPTION` | true | Browser encrypts API keys before sending them (needs HTTPS, which Railway provides) |
| `EXPERIENCE_IMPROVEMENT` | false | Anonymous usage stats to the NOFX team - set true to opt in |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/nofx-trading)
