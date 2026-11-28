# Deploy OpenObserve on Railway

Self-hosted observability: logs, metrics, traces and RUM in one.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openobserve-3)

## About

OpenObserve is an open-source observability platform — logs, metrics, traces, RUM, dashboards, and alerts in one web UI. A self-hosted alternative to Datadog, Splunk, and the ELK stack, it ships as a single Rust binary in a 180 MB image and stores everything on one volume. No ClickHouse, no Kafka, no companion database.

Hosting OpenObserve takes one service and one volume. The web UI and ingestion APIs listen on port `5080`; the admin account is generated at deploy time from an email you set and an auto-generated password you copy from the service variables. All data — streams, dashboards, and stored telemetry — lives under `/data` on the volume, and the SQLite metadata store comes embedded, so redeploys lose nothing. Ingestion works out of the box over HTTP from OpenTelemetry collectors, Vector, Fluent Bit, or any agent that speaks its OpenSearch/Elasticsearch-compatible API. For long-term retention at scale, an S3-compatible bucket can replace local disk later without changing the deployment shape.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openobserve | `openobserve/openobserve:v1.2.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5080 | Auto-set. The port Railway routes to and healthchecks; the app listens on 5080. |
| `ZO_ROOT_USER_EMAIL` | root@example.com | FILL IN: the admin sign-in email; change it to your own address. |
| `ZO_ROOT_USER_PASSWORD` | (secret) | Auto-generated at deploy, guaranteed to satisfy OpenObserve's password policy (lower + upper + digit + special). Admin password - copy it from the Variables tab after deploy to sign in. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/openobserve-3)
