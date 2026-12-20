# Deploy Stock Financial Analysis with yfinance on Railway

Stock financial analysis using Yahoo Finance data via yfinance; no API key.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/H1p-V2)

## About

Stock financial analysis involves retrieving and visualising current and historical market data for a given stock ticker. This template uses [Streamlit](https://streamlit.io/) with the [yfinance](https://github.com/ranaroussi/yfinance) library to display key financial metrics interactively, with no API key required.

*Updated November 2026*

Hosting a stock financial analysis app requires a Python runtime with access to market data and a web server to serve the Streamlit interface. This template deploys a single Streamlit app that pulls Yahoo Finance data through yfinance. The app shows company details (sector, industry, market cap, enterprise value, employees), a price chart with selectable ranges from 1 day to 5 years, price metrics including day and 52-week highs and lows, business metrics such as forward EPS, forward P/E, PEG ratio, dividends and analyst recommendation, and the share price move after each of the last 12 earnings reports. Railway handles all infrastructure provisioning, so no manual server configuration is required.

Yahoo sometimes rate-limits requests from cloud servers. The app caches responses for 15 minutes to reduce repeat calls, and shows a short message asking you to retry if Yahoo does block a request.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| streamlit-yfinance | [alphasecio/streamlit-yfinance](https://github.com/alphasecio/streamlit-yfinance) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8501 | Port Streamlit listens on; Railway routes public traffic to it. |

## Configuration

- **Start command:** `streamlit run streamlit_app.py`
- **Healthcheck:** `/_stcore/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** Python, Jupyter Notebook

[View on Railway →](https://railway.com/deploy/H1p-V2)
