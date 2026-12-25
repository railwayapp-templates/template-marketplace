# Deploy Vibe-Trading - self-hosted QuantConnect and Composer alternative on Railway

AI market research agent with backtesting

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vibe-trading-self-hosted-quantconnect-an)

## About

Vibe-Trading is an AI research agent for stocks, crypto, futures and forex. You ask a question in plain words, like "Compare AAPL and MSFT over 2024", and it gets the market data, runs the backtest and writes a report with charts. It is a free, open-source alternative to tools like QuantConnect and Composer, and it runs in your own project.

On your own computer, scheduled research and long backtests stop when you close the laptop. This template keeps the app online, so they continue, and you can open the results from your phone. Railway builds the newest version from the official GitHub repository. Your chats, reports, paper accounts and settings stay on a volume, so they survive a restart or an update.

This is a community template. The Vibe-Trading team did not make it and does not support it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Vibe-Trading | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8899 | Port of the app. The public URL and the health check use it. Do not change. |
| `API_AUTH_KEY` | (secret) | Your password for the app. Generated for you. After the deploy, copy it and paste it one time in the app: Settings > Local API access > Server API key. |
| `FORWARDED_ALLOW_IPS` | 100.64.0.0/10,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,fc00::/7 | Tells the app to trust the Railway proxy, so that it accepts chat messages over HTTPS. Do not change. |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R vibe:vibe /home/vibe/.vibe-trading && export HOME=/home/vibe && exec setpriv --reuid=vibe --regid=vibe --init-groups vibe-trading serve --host 0.0.0.0 --port "$PORT"'`
- **Healthcheck:** `/live`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/vibe/.vibe-trading`

**Category:** AI/ML · **Languages:** Python, TypeScript, JavaScript, HTML, CSS, PowerShell, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/vibe-trading-self-hosted-quantconnect-an)
