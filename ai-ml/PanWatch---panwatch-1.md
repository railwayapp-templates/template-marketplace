# Deploy PanWatch on Railway

Self-hosted stock watcher with AI analysis and price alerts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/panwatch-1)

## About

[PanWatch](https://github.com/TNT-Likely/PanWatch) is a self-hosted stock monitoring assistant: it watches your watchlist, runs AI analysis with a model you configure and sends alerts to your notification channels.

This template runs the official `sunxiao0721/panwatch:latest` image with a persistent volume at `/app/data`. Sign-in is preconfigured: the username is `admin` and the password is the generated `AUTH_PASSWORD` variable (see the service Variables tab). After signing in, add an OpenAI-compatible AI provider under Settings, AI Services. Note that the image defaults to the Asia/Shanghai timezone; change the `TZ` variable if you need another.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PanWatch | `sunxiao0721/panwatch:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JWT_SECRET` | (secret) |
| `AUTH_PASSWORD` | (secret) |
| `AUTH_USERNAME` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/panwatch-1)
