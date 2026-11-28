# Deploy Antirion on Railway

Single-binary AI gateway: routing, virtual keys, spend, console

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-antirion-ai-gateway)

## About

This template runs the official Antirion 0.1.1 release as one Railway service with a persistent volume, giving you a single domain that serves the admin console and the OpenAI, Anthropic and Gemini compatible API.

Antirion is open-source software under the Apache-2.0 license, so the code, the gateway and the console are yours to run.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Antirion | `ghcr.io/onepush-dev/antirion:0.1.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ANTIRION_PUBLIC_ORIGIN` | - | Public HTTPS origin of the console and Admin API (this service's domain) |
| `ANTIRION_DATA_PLANE_URL` | - | Public base URL apps use for the /v1 gateway API (same domain) |
| `ANTIRION_BOOTSTRAP_TOKEN` | (secret) | Generated admin token; paste it into the console at /ui/ to sign in |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/antirion`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-antirion-ai-gateway)
