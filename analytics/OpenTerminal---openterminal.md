# Deploy OpenTerminal on Railway

Market dashboard with charts, news, crypto, and portfolio tracking

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openterminal)

## About

OpenTerminal is a self-hosted market dashboard that brings stock charts, quotes, news, cryptocurrency markets, economic calendars, and portfolio tracking into one keyboard-driven workspace. It combines free public data sources with an interactive web interface, persistent SQLite storage, and an optional AI assistant, making personal market research accessible without paid subscriptions.

This template runs the Next.js web UI and Express API together in one Docker-based Railway service. Railway provides HTTPS, deployment logs, and a persistent volume. The API stays on loopback inside the container, and the web server proxies browser API requests.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openterminal)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | `xiaosong233/openterminal-railway:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Public web listener and Railway routing port. |
| `API_KEY` | (secret) | Generated server-to-server secret; does not add dashboard login. |
| `API_URL` | http://127.0.0.1:4000 | Internal upstream URL used by the web proxy. |
| `API_HOST` | 127.0.0.1 | Keep Express private inside the container. |
| `API_PORT` | 4000 | Separate internal API port. |
| `DATA_DIR` | /app/data | SQLite directory on the persistent volume. |
| `HOSTNAME` | 0.0.0.0 | Bind Next.js to all container interfaces. |
| `WEB_ORIGIN` | - | Public web origin allowed by Express CORS. |
| `TRUST_PROXY` | 0 | Leave disabled unless running an explicitly trusted reverse proxy. |

## Configuration

- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/openterminal)
