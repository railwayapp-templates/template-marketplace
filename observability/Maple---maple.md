# Deploy Maple on Railway

OpenTelemetry traces, logs and metrics in one self-hosted container

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/maple)

## About

Maple is an OpenTelemetry observability platform. Point your apps' OTLP exporters at it and you get traces, logs and metrics in one dashboard, with a query API and a CLI on top. The self-hosted build runs as a single container with its own local store, so there is no database to set up.

The template runs the official Maple image with a volume at `/data` for the store, a health check on `/health`, and a public HTTPS domain. It also generates the two secrets on deploy: `MAPLE_LOCAL_INGEST_KEY`, which your apps use to send telemetry, and `MAPLE_LOCAL_ACCESS_TOKEN`, which you use to sign in to the dashboard. Copy both from the service's Variables tab once the deploy finishes. Keep the service at one replica, because the store lives on the volume and a second replica would not share it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| maple | `ghcr.io/mapletechlabs/maple:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MAPLE_LOCAL_INGEST_KEY` | - | Key your apps send with their OTLP telemetry. Generated for you, so leave it as is. |
| `MAPLE_LOCAL_ACCESS_TOKEN` | (secret) | Token for signing in to the dashboard and the query API. Generated for you, so leave it as is. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/maple)
