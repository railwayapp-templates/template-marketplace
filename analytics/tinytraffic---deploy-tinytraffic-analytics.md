# Deploy tinytraffic on Railway

Tiny cookie-free web analytics: one Go binary, one DuckDB file

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-tinytraffic-analytics)

## About

This template deploys tinytraffic, a small cookie-free web analytics server, as one Railway service with a volume for its DuckDB file. It is independent community packaging of egoist/tinytraffic, not affiliated with or endorsed by the upstream author.

Your analytics data stays with you. tinytraffic is AGPL-3.0 open-source software that stores its sites, events and settings in a single DuckDB file on a volume attached to your own service, so nothing is sent to a third-party analytics host. The generated TT_PASSWORD is applied on first start so nobody else can claim the setup screen, and a later password change belongs in the dashboard.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tinytraffic | `ghcr.io/onepush-dev/tinytraffic:0.3.2` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TT_PASSWORD` | (secret) | Generated dashboard password, applied on first start so nobody else can claim the setup screen. Change it later in the dashboard. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/deploy-tinytraffic-analytics)
