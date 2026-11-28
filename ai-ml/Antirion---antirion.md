# Deploy Antirion on Railway

Deploy Antirion on Railway. Official AI gateway image. Always latest.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/antirion)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/antirion?referralCode=9uHSFr&utm_medium=integration&utm_source=template&utm_campaign=generic)

Antirion is an open-source AI gateway: one Rust binary, with the admin console built in, between your apps and every model provider. Point official SDKs at a single URL, then route, budget, guard, and log calls to OpenAI, Anthropic, Gemini, Bedrock, and many others. A standalone node keeps state in an embedded store—no PostgreSQL or Valkey required.

This template runs the official image (`eliasbiondo/antirion:latest`) with one volume at `/var/lib/antirion`. A new deploy or rebuild pulls the newest release rather than a pinned third-party image. It gives each plane its own HTTPS domain:

- **Console domain** (Antirion, port 8081): the admin console and Admin API. The console lives at **`/ui/`**, so open `https://<console-domain>/ui/`. The root path returns a `not_found` JSON, which is expected.
- **API domain** (a small Caddy service, port 3000, proxying Antirion's private port 8080): the `/v1` data plane your apps and SDKs call.

The image is distroless and runs as UID 65532. The bootstrap token is set as a Railway variable so you can copy it from the Variables tab.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Caddy Port (for API) | [douglasrubims/railway-second-port](https://github.com/douglasrubims/railway-second-port) | Web service |
| Antirion | `eliasbiondo/antirion:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TARGET_PORT` | Caddy Port (for API) | 8080 | Target port |
| `TARGET_DOMAIN` | Caddy Port (for API) | - | Target private domain |
| `ANTIRION_PUBLIC_ORIGIN` | Antirion | - | The console's address |
| `ANTIRION_DATA_PLANE_URL` | Antirion | - | The data plane's address shown in the console |
| `ANTIRION_BOOTSTRAP_TOKEN` | Antirion | (secret) | Your own admin token instead of a generated one |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/-/readyz`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/antirion)
