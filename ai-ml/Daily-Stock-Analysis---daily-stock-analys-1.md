# Deploy Daily Stock Analysis on Railway

LLM-based analysis of watchlist stocks with a web workbench and API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/daily-stock-analys-1)

## About

[Daily Stock Analysis](https://github.com/ZhuLinsen/daily_stock_analysis) analyses a watchlist of stocks (mainly China A-shares, also HK and US) with an LLM, combining market data, news and technical indicators into a daily decision report.

This template runs the official `zhulinsen/daily_stock_analysis:latest` image with a persistent volume at `/app/data`. The service starts in web/API mode (`main.py --serve-only`) on port 8000. Reports and the database live on the volume. Analysis needs an LLM key and a stock list, which you set in the web settings page or as service variables (for example `GEMINI_API_KEY`, `OPENAI_API_KEY` with `OPENAI_BASE_URL`, and `STOCK_LIST`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Daily Stock Analysis | `zhulinsen/daily_stock_analysis:latest` | Web service |

## Configuration

- **Start command:** `python main.py --serve-only --host 0.0.0.0 --port 8000`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/daily-stock-analys-1)
