# Deploy Grafana on Railway

Grafana with Loki, Tempo and Prometheus: logs, traces, metrics via OTLP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grafana-5)

## About

[Grafana](https://github.com/grafana/grafana) with [Loki](https://github.com/grafana/loki), [Tempo](https://github.com/grafana/tempo) and [Prometheus](https://github.com/prometheus/prometheus) is the open-source observability stack: logs, traces and metrics from your apps in one place, sent over OpenTelemetry. This template runs all four plus an OpenTelemetry Collector on Railway, wired together and ready to receive data.

The template runs five services, all official images pinned to current releases (Grafana 13.3.1, Loki 3.7.10, Tempo 3.1.1, Prometheus 3.16.0, Collector 0.165.0). The OpenTelemetry Collector is the only public ingest endpoint: your apps send OTLP over HTTPS to `OTLP_ENDPOINT` with the generated `INGEST_TOKEN` as a bearer token, and requests without it get a 401.

Behind it, Tempo stores traces, Loki stores logs (its OTLP endpoint keeps attributes as labels) and Prometheus stores metrics, including the span metrics and service graphs Tempo writes to it. They stay private on Railway's network, each with its own volume. Grafana has them provisioned as linked data sources, so from a trace you jump to its logs and metrics, and from a metric exemplar to its trace. Sign in with `GF_SECURITY_ADMIN_USER` and the generated `GF_SECURITY_ADMIN_PASSWORD`; sign-up and anonymous access are off.

Retention is set so the volumes don't fill up: Loki deletes logs after 30 days (`LOKI_RETENTION_PERIOD`) and Prometheus keeps 30 days or 4 GB (`PROMETHEUS_RETENTION_TIME` / `_SIZE`), whichever comes first. Raise them together with the volumes on a Pro plan.

Before publishing I tested it on Railway. Grafana's API returned 401 without a login and listed the three data sources with one. The collector returned 401 for OTLP without the token. With the token I sent a trace, a log line and a gauge metric over OTLP/HTTP; through Grafana's data source proxy the trace came back from Tempo, the log from Loki and the metric (42) from Prometheus within a second. After restarting all five services at once, the trace, the log and the metric were all still there.

Idle, the stack used about 1 GB of RAM in total (most of it Grafana), a little over $10 a month on Railway's usage pricing; it grows with how much you send.

To point an app at it, set the standard OpenTelemetry variables:

```
OTEL_EXPORTER_OTLP_ENDPOINT=
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Bearer 
OTEL_SERVICE_NAME=my-app
```

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Tempo | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /lgtm-tempo) | Database |
| Collector | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /lgtm-collector) | Web service |
| Prometheus | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /lgtm-prometheus) | Database |
| Grafana | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /lgtm-grafana) | Web service |
| Loki | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /lgtm-loki) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Tempo | 3200 | Tempo port (private) |
| `PROMETHEUS_REMOTE_WRITE_URL` | Tempo | - | Where Tempo writes span metrics and service graphs |
| `PORT` | Collector | 13133 | Health check port |
| `INGEST_TOKEN` | Collector | (secret) | Bearer token every app must send (generated): OTEL_EXPORTER_OTLP_HEADERS=Authorization=Bearer <token> |
| `LOKI_OTLP_URL` | Collector | - | Loki's OTLP endpoint over the private network |
| `OTLP_ENDPOINT` | Collector | - | OTLP/HTTP endpoint for your apps: OTEL_EXPORTER_OTLP_ENDPOINT |
| `TEMPO_OTLP_URL` | Collector | - | Tempo over the private network |
| `PROMETHEUS_OTLP_URL` | Collector | - | Prometheus's OTLP endpoint over the private network |
| `PORT` | Prometheus | 9090 | Prometheus port (private) |
| `PROMETHEUS_RETENTION_SIZE` | Prometheus | 4GB | Keep metrics up to this size (the Hobby volume is 5 GB) |
| `PROMETHEUS_RETENTION_TIME` | Prometheus | 30d | Keep metrics this long |
| `PORT` | Grafana | 3000 | Port Railway routes to |
| `LOKI_URL` | Grafana | - | Loki data source |
| `TEMPO_URL` | Grafana | - | Tempo data source |
| `GRAFANA_URL` | Grafana | - | Open this and sign in with GF_SECURITY_ADMIN_USER and GF_SECURITY_ADMIN_PASSWORD |
| `PROMETHEUS_URL` | Grafana | - | Prometheus data source |
| `GF_SERVER_ROOT_URL` | Grafana | - | Public URL; set your custom domain here if you add one |
| `GF_SECURITY_ADMIN_USER` | Grafana | (secret) | Grafana admin user |
| `GF_USERS_ALLOW_SIGN_UP` | Grafana | false | No self sign-up; invite people under Administration, Users |
| `GF_AUTH_ANONYMOUS_ENABLED` | Grafana | false | No anonymous access |
| `GF_SECURITY_ADMIN_PASSWORD` | Grafana | (secret) | Its password (generated) |
| `GF_ANALYTICS_REPORTING_ENABLED` | Grafana | false | Usage reporting off |
| `PORT` | Loki | 3100 | Loki port (private) |
| `LOKI_RETENTION_PERIOD` | Loki | 720h | Delete logs older than this (720h = 30 days) |

## Configuration

- **Healthcheck:** `/ready`
- **Volume:** `/var/tempo`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/-/ready`
- **Volume:** `/prometheus`
- **Healthcheck:** `/api/health`
- **Volume:** `/var/lib/grafana`
- **Volume:** `/loki`

**Category:** Observability · **Tags:** grafana, loki, tempo, prometheus, opentelemetry, observability · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/grafana-5)
