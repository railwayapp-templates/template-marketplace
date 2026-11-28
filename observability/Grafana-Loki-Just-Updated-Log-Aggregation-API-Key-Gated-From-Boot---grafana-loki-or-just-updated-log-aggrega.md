# Deploy Grafana Loki | (Just Updated) Log Aggregation API, Key-Gated From Boot on Railway

Grafana Loki log aggregation push and LogQL query API with generated key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grafana-loki-or-just-updated-log-aggrega)

## About

**Built for an LLM agent to deploy and use.** There is nothing to fill in: the API key is generated at deploy time, every request except the health probe needs it, logs are kept for 31 days on a volume, and the contract below lists every URL and variable name with one script that checks health, auth, a push and a query.

Grafana Loki is a log aggregation system: you push log lines with labels over HTTP and query them back with LogQL. This template runs Loki 3.7 as a single service behind a small wrapper that puts an API key in front of the push and query API, turns retention on, and sizes the Go runtime to the container's CPU and memory quota.

This template runs one service, built from the official **grafana/loki** `3.7.9` image (pinned by digest) in the public wrapper [bon5co/loki-railway](https://github.com/bon5co/loki-railway), with the volume at `/loki`. The stock Loki has no authentication, so a public URL would let anyone write to or read your logs. In this template a Caddy proxy listens on the Railway port and forwards to Loki only when the request carries the key, either as `Authorization: Bearer` plus the value of `LOKI_API_KEY` or as HTTP basic auth with user `loki` and the same key as the password. Anything else gets 401. Only `/healthz` is open, and it reports whether Loki is ready.

Loki runs in single-binary mode with filesystem storage on the volume, a TSDB index, and the compactor with retention switched on, so old chunks are actually deleted (31 days by default, set `LOKI_RETENTION_PERIOD` to change it, for example `168h`). Ingestion is capped at 8 MB per second per tenant (`LOKI_INGESTION_RATE_MB`) and samples older than 7 days are refused (`LOKI_REJECT_OLD_SAMPLES_MAX_AGE`). The Go runtime reads the container's CPU quota and memory limit at boot instead of the host's, so it does not oversubscribe the container.

Promtail, Grafana Alloy, Vector, Fluent Bit and the Docker Loki driver all push to `/loki/api/v1/push` and can send the key as a bearer token or as basic auth. Grafana reads from Loki with a Loki data source whose URL is the private URL below and whose custom HTTP header `Authorization` is `Bearer` plus the key.

### Agent contract

- Public URL: `https://`, on the `loki` service (set `LOKI_URL` to it, no trailing slash)
- Private URL: `http://loki.railway.internal:8080` (key required)
- Credentials: the key is in `LOKI_API_KEY` (on the `loki` service)
- Auth: send `Authorization: Bearer LOKI_API_KEY`, or basic auth with user `loki` and `LOKI_API_KEY` as the password, on every request except `/healthz`; a missing or wrong key gets 401
- Health: `GET /healthz` returns 200 with no credentials once Loki is ready (about 30 seconds after start)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| loki | `ghcr.io/bon5co/loki-railway:3.7.9@sha256:936f8fb4584937136d215f28f6d00c8982457b7668cbb6a20546557e48db62e1` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LOKI_API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/loki`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/grafana-loki-or-just-updated-log-aggrega)
