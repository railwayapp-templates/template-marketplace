# Deploy Freqtrade on Railway

Open-source crypto trading bot with FreqUI, starting in dry-run mode

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/freqtrade-1)

## About

[Freqtrade](https://github.com/freqtrade/freqtrade) is a free, open-source crypto trading bot written in Python: strategies, backtesting, hyperopt, dry-run paper trading and a web UI (FreqUI).

This template runs the official `freqtradeorg/freqtrade:stable` image in **dry-run (paper trading) mode** on Kraken with the bundled sample strategy, so no money and no exchange keys are involved. A volume at `/freqtrade/user_data` keeps strategies, data and the trade database. Open the public URL to reach FreqUI, add the bot with this same URL, user `admin` and the generated `FREQTRADE__API_SERVER__PASSWORD` variable from the service. To trade for real you must change the start command and supply your own config, strategy and exchange keys; do that only after testing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Freqtrade | `freqtradeorg/freqtrade:stable` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `FREQTRADE__API_SERVER__PASSWORD` | (secret) |
| `FREQTRADE__API_SERVER__USERNAME` | (secret) |
| `FREQTRADE__API_SERVER__WS_TOKEN` | (secret) |
| `FREQTRADE__API_SERVER__JWT_SECRET_KEY` | (secret) |

## Configuration

- **Start command:** `sh -c 'sudo chown -R ftuser:ftuser /freqtrade/user_data && freqtrade create-userdir --userdir /freqtrade/user_data && exec freqtrade trade --dry-run --config /freqtrade/config_examples/config_kraken.example.json --strategy SampleStrategy --db-url sqlite:////freqtrade/user_data/tradesv3.dryrun.sqlite'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/freqtrade/user_data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/freqtrade-1)
