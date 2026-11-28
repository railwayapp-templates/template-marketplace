# Deploy NiubiGEO AI Brand Visibility Tracker (GEO) on Railway

See how AI models describe your brand and competitors, with evidence.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/niubigeo-v03-ai-brand-visibility-tracker)

## About

NiubiGEO is an open-source (Apache-2.0) GEO research tool. It asks AI models about your domain and your keywords, then shows how they describe you, which competitors they name, the original answers and the sources they returned. This community template runs NiubiGEO v0.3.3 behind a login on its own HTTPS address, with scheduled monitoring and persistent storage.

NiubiGEO has two processes: a web workbench and a scheduling worker that runs saved schedules and keyword monitors. Both work on the same folder of JSON files; there is no database. NiubiGEO has no login of its own, and its docs say the workbench must not be exposed without one. This template runs the official v0.3.3 image, pinned by digest, with both processes in one private service on a Railway volume. A Caddy gateway with HTTP basic auth and a generated password is the only public entry point. Model calls go to OpenRouter or another provider with your own key.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NiubiGEO | [baranberkay96/niubigeo-railway](https://github.com/baranberkay96/niubigeo-railway) (branch: main) (root: /services/niubigeo) | Database |
| NiubiGEO Gateway | [baranberkay96/niubigeo-railway](https://github.com/baranberkay96/niubigeo-railway) (branch: main) (root: /services/gateway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | NiubiGEO | :: | Bind address. :: listens on IPv4 and IPv6 of the private network (Node is dual-stack). |
| `PORT` | NiubiGEO | 8787 | Port the workbench listens on; Railway's healthcheck (/health) and the gateway use it. |
| `NIUBIGEO_IMAGE` | NiubiGEO | ghcr.io/albert-weasker/niubigeo:v0.3.3@sha256:5950b779edc0de9c3e869cdbbb6166a8053e0e7c209f7d00a8ca680d43c5841f | NiubiGEO image used as the build base (tag + digest). Change it and redeploy to upgrade; a snapshot is saved first. |
| `PRODUCT_DATA_DIR` | NiubiGEO | /app/data/product-v2 | Projects, model settings, runs, raw answers and evidence (JSON files). Keep it inside /app/data. |
| `OPENROUTER_API_KEY` | NiubiGEO | (secret) | Recommended. OpenRouter key (openrouter.ai/keys) for the workbench and scheduled runs. Empty: connect a key in the browser per session. |
| `MONITORING_DATA_DIR` | NiubiGEO | /app/data | Data root on the volume: product data, worker status, pre-upgrade snapshots (backups/). |
| `NIUBIGEO_SNAPSHOT_KEEP` | NiubiGEO | 3 | Pre-upgrade snapshots kept in /app/data/backups (a copy is saved when the NiubiGEO version changes). 0 disables them. |
| `NIUBIGEO_WORKER_ENABLED` | NiubiGEO | true | Run the scheduling worker for schedules and keyword monitors. Due runs call models and cost API credits; false turns it off. |
| `NIUBIGEO_WORKER_POLL_SECONDS` | NiubiGEO | 60 | How often the worker looks for due runs, in seconds (10 or more). |
| `NIUBIGEO_ALLOW_LOCAL_PROVIDERS` | NiubiGEO | false | true allows http and private-network model endpoints, e.g. an Ollama service in this project. Only for trusted users. |
| `NIUBIGEO_VIDEO_ADVISOR_ENABLED` | NiubiGEO | false | true shows upstream's advisor card, a link to the NiubiGEO team's external service. Off by default. |
| `PORT` | NiubiGEO Gateway | 8080 | Port the gateway listens on; the public domain and the healthcheck (/healthz) use it. |
| `NIUBIGEO_URL` | NiubiGEO Gateway | - | Open this and log in with BASIC_AUTH_USERNAME and BASIC_AUTH_PASSWORD. |
| `NIUBIGEO_UPSTREAM` | NiubiGEO Gateway | - | NiubiGEO on the private network; this gateway is its only public entry point. |
| `BASIC_AUTH_PASSWORD` | NiubiGEO Gateway | (secret) | Login password, generated at deploy (16+ characters). Hashed with bcrypt at start. Change and redeploy to rotate. |
| `BASIC_AUTH_USERNAME` | NiubiGEO Gateway | (secret) | Login name for NiubiGEO (A-Z a-z 0-9 . _ -). |
| `NIUBIGEO_GATEWAY_SESSION_SECRET` | NiubiGEO Gateway | (secret) | Signs the gateway's session cookie (32+ characters). Changing it signs everyone out. |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/app/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Tags:** niubigeo, geo, generative-engine-optimization, ai-visibility, brand-monitoring · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/niubigeo-v03-ai-brand-visibility-tracker)
