# Deploy Yolorouter on Railway

Self-hosted OpenAI-compatible LLM gateway with failover and keys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-yolorouter-llm-gateway)

## About

This template deploys Yolorouter, an open-source LLM gateway, as a single Go service with an admin console on Railway.

This template runs the Yolorouter v0.2.9 image as one Go application, with a persistent volume at /yolorouter holding the generated config and the SQLite database.

You still choose your upstream provider keys, the models you expose, and the client keys you issue. Back up the volume, because deleting the service does not keep a copy of that data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Yolorouter | `ghcr.io/onepush-dev/yolorouter:0.2.9` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `YOLOROUTER_ADMIN_PASSWORD` | (secret) | Generated password for the admin account created on first boot (user admin); change it later in the console. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/yolorouter`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-yolorouter-llm-gateway)
