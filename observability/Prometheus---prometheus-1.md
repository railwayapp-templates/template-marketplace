# Deploy Prometheus on Railway

Metrics collection, time-series storage and alerting toolkit

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/prometheus-1)

## About

[Prometheus](https://github.com/prometheus/prometheus) is a monitoring system and time-series database: it scrapes metrics from HTTP endpoints, stores them and lets you query and alert on them with PromQL.

This template runs the official `prom/prometheus:latest` image with a persistent volume at `/prometheus`. It starts with the default configuration, which scrapes only itself, so the expression browser works immediately. Time-series data is kept on the volume. To scrape your own targets, point it at a configuration file of your own.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Prometheus | `prom/prometheus:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/prometheus`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/prometheus-1)
