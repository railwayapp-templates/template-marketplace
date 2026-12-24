# Deploy Quickwit on Railway

Open source log and trace search engine with OpenTelemetry ingest

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/quickwit-2)

## About

Quickwit is an open-source search engine for logs and traces, written in Rust on top of the Tantivy library. This template runs a single Quickwit 0.9 node on Railway with its data on a volume, behind a gateway that asks for a username and password, so the UI, the search API and the OpenTelemetry endpoint are ready right after deploy.

Quickwit indexes JSON documents and keeps them as compact splits that it searches in place, which makes it cheap to keep months of logs. It ships a web UI, a REST API, an Elasticsearch-compatible search API and a built-in OpenTelemetry endpoint for logs and traces.

Quickwit has no login of its own, so this template splits it in two:

- **Quickwit**: the official `quickwit/quickwit` image as a single node, private to the project, with indexes and metadata on a volume.
- **Gateway**: a small Caddy proxy with the only public domain. Every request needs the username and password from its variables, except the `/health/livez` health check.

The Dockerfiles and the Caddy config are public at [github.com/ThallesP/quickwit-on-railway](https://github.com/ThallesP/quickwit-on-railway).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Quickwit | [ThallesP/quickwit-on-railway](https://github.com/ThallesP/quickwit-on-railway) (root: /quickwit) | Database |
| Gateway | [ThallesP/quickwit-on-railway](https://github.com/ThallesP/quickwit-on-railway) (root: /gateway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `QW_DISABLE_TELEMETRY` | Quickwit | 1 | Stops Quickwit from sending anonymous usage stats to its developers. Remove it to send them. |
| `QW_ENABLE_OTLP_ENDPOINT` | Quickwit | true | Accepts OpenTelemetry logs and traces at /api/v1/otlp. Set to false if you only use the search API. |
| `PORT` | Gateway | 8080 | Port the Gateway listens on. |
| `QUICKWIT_URL` | Gateway | - | Public address of the Quickwit UI and REST API, behind the username and password above. |
| `QUICKWIT_HOST` | Gateway | - | Private hostname of the Quickwit service, which has no public address of its own. |
| `QUICKWIT_PASSWORD` | Gateway | (secret) | Password for the Quickwit UI and API. Generated for you; find it here after deploying. |
| `QUICKWIT_USERNAME` | Gateway | (secret) | Username for the Quickwit UI and API. Every request except the health check needs it. |
| `QUICKWIT_OTLP_ENDPOINT` | Gateway | - | OTLP/HTTP endpoint for your apps' OpenTelemetry exporter. Send the username and password as basic auth. |

## Configuration

- **Volume:** `/quickwit/qwdata`
- **Healthcheck:** `/health/livez`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/quickwit-2)
