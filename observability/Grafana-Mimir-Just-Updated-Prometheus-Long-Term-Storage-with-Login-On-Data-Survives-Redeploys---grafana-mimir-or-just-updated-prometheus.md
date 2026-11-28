# Deploy Grafana Mimir | (Just Updated) Prometheus Long-Term Storage with Login On, Data Survives Redeploys on Railway

Grafana Mimir: Prometheus remote_write + PromQL metrics store, login on

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grafana-mimir-or-just-updated-prometheus)

## About

**Built for an LLM agent to deploy and use.** There is no setup step and nothing to fill in: a 32-character password is generated at deploy time, anonymous requests are refused, and the contract below lists every address, variable name and the one script that proves it works.

Grafana Mimir is an open-source, horizontally scalable long-term store for Prometheus metrics from Grafana Labs. It accepts Prometheus remote write and OpenTelemetry metrics, answers PromQL queries over the Prometheus HTTP API, and is used as the backend for Grafana dashboards and alerting.

This template runs one service, `mimir`, built from the official `grafana/mimir` 3.2.4 image, pinned by digest. Mimir runs in monolithic mode (every component in one process) with block storage on the attached volume, mounted at `/data`, so metrics survive redeploys. A Caddy gateway in the same container listens on the public port and requires HTTP basic auth on every path except `/ready`. Mimir itself listens only on loopback. The entrypoint runs as root only long enough to fix the ownership of the root-owned volume, then starts Mimir and Caddy as unprivileged users. Metrics are kept for 30 days by default; set `MIMIR_RETENTION` (for example `90d`, or `0` to keep forever) and redeploy to change that. Multi-tenancy is off, so no tenant header is needed.

Filesystem storage suits one node and moderate ingest. For a clustered setup, use the object-storage mode from the upstream documentation.

### Agent contract

- Public URL: `MIMIR_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`).
- Private URL: `http://mimir.railway.internal:8080`, exposed as `MIMIR_PRIVATE_URL`.
- Credentials: user `admin` (set in the image; add a `MIMIR_USERNAME` variable to the service to use another name), password in the `MIMIR_PASSWORD` variable.
- Auth: HTTP basic auth on every path except `/ready`. Anonymous requests and wrong passwords get `401`.
- Health: `GET /ready` returns 200 once the ingester is ready (about 15 seconds after start).
- API: write with Prometheus remote write at `/api/v1/push` or OTLP at `/otlp/v1/metrics`; read with the Prometheus API under `/prometheus/api/v1/` (`query`, `query_range`, `label/__name__/values`).

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mimir | `ghcr.io/bon5co/grafana-mimir:3.2.4@sha256:8981a4e07121f3bc0e821ae8ffb3aa6e9f4004a02f6a35853c0369a5925ebdf7` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MIMIR_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/grafana-mimir-or-just-updated-prometheus)
