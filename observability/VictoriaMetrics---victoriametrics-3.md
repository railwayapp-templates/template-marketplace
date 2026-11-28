# Deploy VictoriaMetrics on Railway

Fast time series database and Prometheus-compatible monitoring backend

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/victoriametrics-3)

## About

[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) is a fast, cost-effective time series database that accepts Prometheus remote write and many other ingestion formats.

This template runs the official single-node `victoriametrics/victoria-metrics` image with a volume at `/victoria-metrics-data`. The UI is at `/vmui`. Access is protected with basic auth: username `admin`, password is the `VM_PASSWORD` variable on the service. Use the same credentials when pointing Grafana or Prometheus at the URL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| VictoriaMetrics | `victoriametrics/victoria-metrics:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `VM_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c '/victoria-metrics-prod -httpListenAddr=:8428 -storageDataPath=/victoria-metrics-data -httpAuth.username=admin -httpAuth.password=$VM_PASSWORD'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/victoria-metrics-data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/victoriametrics-3)
