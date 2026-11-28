# Deploy Grafana Pyroscope | (Just Updated) Continuous Profiling Server with Login On, Data Survives Redeploys on Railway

Grafana Pyroscope: continuous profiling server, flame graphs, login on

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grafana-pyroscope-or-just-updated-contin)

## About

**Built for an LLM agent to deploy and use.** There is no setup step and nothing to fill in: a 32-character password is generated at deploy time, anonymous requests are refused, and the contract below lists every address, variable name and the one script that proves it works.

Grafana Pyroscope is an open-source continuous profiling server from Grafana Labs. It stores CPU and memory profiles pushed by applications, agents and eBPF collectors, and answers queries as flame graphs through its HTTP API and web UI, so you can see which functions burn the time and memory in production.

This template runs one service, `pyroscope`, built from the official `grafana/pyroscope` 2.4.3 image, pinned by digest. Pyroscope runs in single-binary mode (every component in one process) with block storage, the metastore and the write-ahead state on the attached volume, mounted at `/data`, so profiles survive redeploys. A Caddy gateway in the same container listens on the public port and requires HTTP basic auth on every path except `/ready`. The entrypoint runs as root only long enough to fix the ownership of the root-owned volume, then starts Pyroscope and Caddy as unprivileged users. Profiles are kept for 30 days by default; set `PYROSCOPE_RETENTION` (for example `90d`, or `0` to keep forever) and redeploy to change that.

Pyroscope has no login of its own, so the gateway is the only protection on the public address. Pyroscope also listens on port 4041 inside the container for its own components; that port is not published, but services in the same Railway project can reach it on the private network without a password, so do not run untrusted code in the same project. Filesystem storage suits one node and moderate ingest.

### Agent contract

- Public URL: `PYROSCOPE_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`).
- Private URL: `http://pyroscope.railway.internal:8080`, exposed as `PYROSCOPE_PRIVATE_URL`.
- Credentials: user `admin` (set in the image; add a `PYROSCOPE_USERNAME` variable to the service to use another name), password in the `PYROSCOPE_PASSWORD` variable.
- Auth: HTTP basic auth on every path except `/ready`. Anonymous requests and wrong passwords get `401`. Profiling agents that support it send the same basic auth credentials.
- Health: `GET /ready` returns 200 once all components run (about 10 seconds after start).
- API: push profiles to `/ingest` (folded, pprof) or `/push.v1.PusherService/Push`; query flame graphs at `/pyroscope/render`; the web UI is served at `/`. Fresh data becomes queryable after about one minute.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pyroscope | `ghcr.io/bon5co/grafana-pyroscope:2.4.3@sha256:8fe1cd636bc86b54e9b3c221ace17d62dde7801e94efb20511c0e6bd84176e09` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PYROSCOPE_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/grafana-pyroscope-or-just-updated-contin)
