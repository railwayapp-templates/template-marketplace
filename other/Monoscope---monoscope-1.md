# Deploy Monoscope on Railway

Monoscope | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/monoscope-1)

## About

[Monoscope](https://github.com/monoscope-tech/monoscope) is an open-source, production-grade observability platform designed for logs, metrics, and distributed traces with S3 and TimescaleDB backends. It provides full-text search, high-throughput OpenTelemetry ingestion, natural language telemetry querying, and automated anomaly detection agents.

This 1-click verified deployment template provisions Monoscope on Railway with zero manual configuration. The stack includes the Monoscope core engine, a dedicated TimescaleDB relational database container with persistent block storage, automatic cryptographic secret generation, and automated SSL edge routing.

This deployment stack provisions an isolated multi-service architecture with automated health probes and dedicated persistent storage:

- **Observability Engine (`monoscope`):** The primary Monoscope web dashboard, REST API, and gRPC ingestion server (ports `8080` HTTP and `4317` gRPC). Handles telemetry ingestion, TimeFusion analytics, and AI report generation.
- **Dedicated TimescaleDB Database (`timescaledb`):** PostgreSQL powered by the TimescaleDB extension for hypertable time-series storage, log indexes, and metadata persistence.
- **Persistent Storage Volume:** Attached dedicated block storage mounted at `/var/lib/postgresql/data` ensuring metrics, trace indexes, and configuration state persist across platform redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| timescaledb | `timescale/timescaledb-ha:pg18-all` | Database |
| monoscope | `ghcr.io/monoscope-tech/monoscope:latest` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | timescaledb | (secret) |
| `POSTGRES_PASSWORD` | timescaledb | (secret) |
| `BASIC_AUTH_PASSWORD` | monoscope | (secret) |
| `BASIC_AUTH_USERNAME` | monoscope | (secret) |
| `API_KEY_ENCRYPTION_SECRET_KEY` | monoscope | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/monoscope-1)
