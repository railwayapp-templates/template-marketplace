# Deploy Grafana LGTM on Railway

OpenTelemetry backend: Grafana, Loki, Tempo, Prometheus in one service

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grafana-lgtm)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/grafana-lgtm?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=grafana-lgtm)

[Grafana LGTM](https://github.com/grafana/docker-otel-lgtm) is a complete OpenTelemetry backend in one service: **L**oki for logs, **G**rafana for dashboards and exploring, **T**empo for traces and **M**etrics in Prometheus, plus Pyroscope for profiles and an OpenTelemetry Collector in front of them all. Point any OpenTelemetry SDK at it and your traces, logs and metrics show up in Grafana, already linked to each other. This template runs Grafana Labs' official [`grafana/otel-lgtm`](https://github.com/grafana/docker-otel-lgtm) image on Railway with a login, an ingest token and a volume.

This is a community template, not made or supported by Grafana Labs.

The upstream image is built for laptops: Grafana opens without a password and anyone who can reach the OpenTelemetry ports can write into it. On a public Railway address that won't do, so this template adds:

- **A Grafana login** with a generated admin password (`GF_SECURITY_ADMIN_PASSWORD`); anonymous access and sign-up are off
- **A token for OTLP over the public URL:** senders add `Authorization: Bearer ‹OTLP_TOKEN›`; anything without it gets 401
- **Everything on one volume** at `/data`: dashboards, users, metrics, logs, traces and profiles survive redeploys and upgrades
- **Retention:** metrics, logs and traces older than `RETENTION_DAYS` (7) are deleted, so the volume doesn't fill up
- **A notice page instead of a crash loop** when the service has less than 1 GB of memory or a required variable is empty

**Send telemetry from anywhere** (OTLP over HTTP, which every OpenTelemetry SDK and the Collector speak):

```
OTEL_EXPORTER_OTLP_ENDPOINT=https://‹your-domain›.up.railway.app
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Bearer%20‹OTLP_TOKEN›
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_SERVICE_NAME=my-app
```

**From services in the same Railway project**, use the private network instead; it needs no token and costs no egress (the address follows the service name; this one is for a service called "Grafana LGTM"):

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://grafana-lgtm.railway.internal:4318
```

OTLP over gRPC (port 4317) works on the private network too. It isn't offered on the public address: Railway's public domains carry HTTP, and a TCP proxy would send the token unencrypted.

Then open your Railway URL, sign in as `admin` with the `GF_SECURITY_ADMIN_PASSWORD` variable, and use **Drilldown** (Metrics, Logs, Traces, Profiles) or **Explore**.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Grafana LGTM | `ghcr.io/two-workspaces/grafana-lgtm:5d147c9` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Grafana and OTLP/HTTP are served on. Do not change |
| `OTLP_TOKEN` | (secret) | Senders over the public URL send Authorization: Bearer <OTLP_TOKEN> |
| `RETENTION_DAYS` | 7 | Days of metrics, logs and traces to keep before they are deleted |
| `GF_SECURITY_ADMIN_USER` | (secret) | Grafana admin user name |
| `GF_SECURITY_ADMIN_PASSWORD` | (secret) | Grafana admin password. Changing it here and redeploying sets it again |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/grafana-lgtm)
