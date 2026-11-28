# Deploy Grafana OpenTelemetry Stack by Aulara on Railway

Grafana + OpenTelemetry + SereneDB — LGTM-style stack by Aulara

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grafana-openteleme-1)

## About

**Aulara**’s **Grafana OpenTelemetry** stack: **OpenTelemetry Collector** + **SereneDB** + **Grafana** — a lightweight **LGTM**-style alternative (without Loki/Tempo/Mimir). Deploy once; secrets and private networking are auto-wired.

Built by [Aulara](https://aulara.de).

```text
Apps / agents  --OTLP--&gt;  otel-collector  --OTLP/HTTP--&gt;  serenedb  &lt;--SQL--  grafana
```

Hosting this stack means running three services on Railway: **SereneDB** (volume-backed OTLP ingest + PostgreSQL-wire SQL), an **OpenTelemetry Collector** gateway with Basic Auth multi-tenancy, and **Grafana** for Explore and dashboards. Traffic between services uses Railway private networking. Public HTTPS domains are optional for Grafana and OTLP ingest. Passwords and a demo tenant are generated at deploy time; SereneDB engine memory is left at upstream defaults so you size the Railway service yourself.

| Service | Role |
|---------|------|
| **serenedb** | OTLP ingest + PostgreSQL-wire SQL store (volume-backed) |
| **otel-collector** | OpenTelemetry Collector / OTLP gateway, Basic Auth multi-tenancy |
| **grafana** | Grafana Explore &amp; dashboards |

Source: [github.com/aulara-UG/aulara-observability](https://github.com/aulara-UG/aulara-observability)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| serenedb | [aulara-UG/aulara-observability](https://github.com/aulara-UG/aulara-observability) (root: /serenedb) | Database |
| otel-collector | [aulara-UG/aulara-observability](https://github.com/aulara-UG/aulara-observability) (root: /otel-collector) | Web service |
| grafana | [aulara-UG/aulara-observability](https://github.com/aulara-UG/aulara-observability) (root: /grafana) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | serenedb | (secret) |
| `GRAFANA_DB_PASSWORD` | serenedb | (secret) |
| `OTEL_INGEST_PASSWORD` | serenedb | (secret) |
| `OTEL_INGEST_PASSWORD` | otel-collector | (secret) |
| `GRAFANA_DB_PASSWORD` | grafana | (secret) |
| `GF_SECURITY_ADMIN_PASSWORD` | grafana | (secret) |

## Configuration

- **Volume:** `/var/lib/serenedb`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/health`
- **Volume:** `/var/lib/grafana`

**Category:** Observability · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/grafana-openteleme-1)
