# Deploy Grafana LGTM Stack on Railway

Grafana, Loki, Tempo, Mimir and Alloy with OTLP ingest, all pre-wired

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grafana-lgtm-stack)

## About

This template deploys five services (Grafana, Loki, Tempo, Mimir and Alloy) that are already
connected over Railway's private network. Alloy accepts OTLP over HTTPS on a public domain and
over gRPC on the private network, and routes traces to Tempo, logs to Loki and metrics to Mimir.

Hosting the LGTM stack on Railway means every component runs as its own service with a
persistent volume, pinned image versions and health checks. Grafana is the only service with a
public UI; Loki, Tempo and Mimir stay private. Datasources, trace-to-logs, trace-to-metrics,
exemplars and the service graph are provisioned automatically, so there is nothing to click
together after the deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Tempo | [vergissberlin/railwayapp-lgtm](https://github.com/vergissberlin/railwayapp-lgtm) (root: /tempo) | Database |
| Grafana | [vergissberlin/railwayapp-lgtm](https://github.com/vergissberlin/railwayapp-lgtm) (root: /grafana) | Web service |
| Loki | [vergissberlin/railwayapp-lgtm](https://github.com/vergissberlin/railwayapp-lgtm) (root: /loki) | Database |
| Mimir | [vergissberlin/railwayapp-lgtm](https://github.com/vergissberlin/railwayapp-lgtm) (root: /mimir) | Database |
| Alloy | [vergissberlin/railwayapp-lgtm](https://github.com/vergissberlin/railwayapp-lgtm) (root: /alloy) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Tempo | 3200 | Port the service listens on. Do not change. |
| `TEMPO_REMOTE_WRITE_URL` | Tempo | - | Where Tempo writes service-graph and span metrics (Mimir remote write). |
| `TEMPO_RETENTION_PERIOD` | Tempo | 168h | How long traces are kept (Go duration, e.g. 168h = 7 days). |
| `PORT` | Grafana | 3000 | Port the service listens on. Do not change. |
| `LOKI_HOST` | Grafana | - | Private domain of the Loki service. |
| `MIMIR_HOST` | Grafana | - | Private domain of the Mimir service. |
| `TEMPO_HOST` | Grafana | - | Private domain of the Tempo service. |
| `GF_SERVER_ROOT_URL` | Grafana | - | Public HTTPS URL of Grafana. |
| `GF_SECURITY_ADMIN_USER` | Grafana | (secret) | Grafana administrator username. |
| `GF_SECURITY_ADMIN_PASSWORD` | Grafana | (secret) | Generated Grafana administrator password. |
| `PORT` | Loki | 3100 | Port the service listens on. Do not change. |
| `LOKI_RETENTION_PERIOD` | Loki | 168h | How long logs are kept (Go duration, e.g. 168h = 7 days). |
| `PORT` | Mimir | 9009 | Port the service listens on. Do not change. |
| `MIMIR_RETENTION_PERIOD` | Mimir | 720h | How long metrics are kept (Go duration, e.g. 720h = 30 days). |
| `PORT` | Alloy | 12345 | Port the service listens on. Do not change. |
| `LOKI_HOST` | Alloy | - | Private domain of the Loki service. |
| `MIMIR_HOST` | Alloy | - | Private domain of the Mimir service. |
| `OTLP_TOKEN` | Alloy | (secret) | Generated bearer token that every OTLP client must send to Alloy (Authorization: Bearer <token>). |
| `TEMPO_HOST` | Alloy | - | Private domain of the Tempo service. |

## Configuration

- **Healthcheck:** `/ready`
- **Volume:** `/var/tempo`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/grafana`
- **Volume:** `/loki`
- **Volume:** `/data`
- **Healthcheck:** `/metrics`

**Category:** Observability · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/grafana-lgtm-stack)
