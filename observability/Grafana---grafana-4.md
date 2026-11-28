# Deploy Grafana on Railway

Dashboards and alerts for metrics, logs and traces from many sources

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grafana-4)

## About

[Grafana](https://github.com/grafana/grafana) is an open-source platform for dashboards, alerting and exploring metrics, logs and traces from sources such as Prometheus, Loki, PostgreSQL and many more.

This template runs the official `grafana/grafana:latest` image with a persistent volume at `/var/lib/grafana`, so dashboards, users and data sources survive redeploys. The admin user is `admin`, and its password is generated into the `GF_SECURITY_ADMIN_PASSWORD` variable of the service; read it in the Variables tab in Railway and sign in at the public URL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Grafana | `grafana/grafana:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `GF_SECURITY_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/grafana`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/grafana-4)
