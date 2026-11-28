# Deploy Parseable | (Just Updated) Log Analytics Database, Ingest Over HTTP, Query With SQL, Data Survives Redeploys on Railway

Parseable log analytics: ingest logs over HTTP, query with SQL, on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/parseable-or-just-updated-log-analytics-)

## About

**Built for an LLM agent to deploy and use.** There is no wizard and no form to fill in: an admin password is generated at deploy time, and the contract below lists every URL, variable name and the one script that proves it works. Create a log stream, ship logs with a single `curl`, and query them with SQL.

Parseable is an open-source (AGPL-3.0) log analytics database written in Rust: it stores logs as compressed Parquet files and answers SQL queries over them. This template runs the official **Parseable 2.8.0** image, pinned by digest, in local-store mode with the data on a Railway volume. Parseable's Docker Hub image stops at 2.8.0, which is why that is the version here.

This template runs one service with a volume at `/data`. Logs that arrive are buffered under `/data/staging` and written as Parquet under `/data/store`, so streams and their data are still there after a redeploy. The admin user is `admin` and the password is the generated variable `P_PASSWORD`; every API call needs it. Usage telemetry is switched off. Parseable also listens on port 8001 (live tail) and 8002 (Arrow Flight) inside the container; only the HTTP API on 8080 is exposed publicly.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `parseable` service, also published as the variable `PARSEABLE_URL`
- Private URL: `http://parseable.railway.internal:8080` (also the variable `PARSEABLE_PRIVATE_URL`), for services in the same project that ship logs
- Credentials: user `admin` (fixed), password in the variable `P_PASSWORD`. It stays the same across redeploys.
- Auth: HTTP basic auth, `-u admin:$P_PASSWORD`, on every call under `/api/v1/` except the liveness and readiness probes. A call with no credential returns 401.
- Health: `GET /api/v1/liveness` returns 200, no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| parseable | `ghcr.io/bon5co/parseable:2.8.0@sha256:cc6c921b4e15dd1be7830b4e0d34ef0dc75276b79800e09c931d67362cce790b` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `P_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/liveness`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/parseable-or-just-updated-log-analytics-)
