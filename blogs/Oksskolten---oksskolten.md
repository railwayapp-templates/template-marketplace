# Deploy Oksskolten on Railway

AI RSS reader: full-text articles, LLM summaries, translation, search

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/oksskolten)

## About

Oksskolten is an AI-native RSS reader. For every article in every feed, it fetches the original page, extracts the full text with Mozilla Readability, and stores it as clean Markdown. You can then read, search, summarize, translate and chat with your feeds without leaving the app.

This template runs the same production stack that upstream ships in `compose.prod.yaml`. It has four services on Railway's private network:

- **Oksskolten**: the server and the web app, with a volume at `/data` for the SQLite database.
- **Meilisearch**: full-text search over every stored article, with its own volume.
- **RSS-Bridge**: makes feeds for sites that do not publish one.
- **FlareSolverr**: a headless Chromium that fetches pages behind a JavaScript challenge.

Only the Oksskolten service has a public domain. Secrets are generated for each deploy, and there is nothing to fill in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Oksskolten | `ghcr.io/babarot/oksskolten:latest` | Web service |
| FlareSolverr | `ghcr.io/flaresolverr/flaresolverr:latest` | Worker |
| Meilisearch | `getmeili/meilisearch:v1.57.0` | Database |
| RSSBridge | `rssbridge/rss-bridge:latest@sha256:b238e1bc3d13408460fff7924dd5e5999573bd4006e25b8c211a5f6c289d01b0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Oksskolten | 3000 | Port the server listens on. |
| `DATA_DIR` | Oksskolten | /data | Data directory on the volume. |
| `NODE_ENV` | Oksskolten | production | Run mode. |
| `MEILI_URL` | Oksskolten | - | Meilisearch private URL for full-text search. |
| `DATABASE_URL` | Oksskolten | file:/data/rss.db | SQLite database file on the volume. |
| `CRON_SCHEDULE` | Oksskolten | */5 * * * * | How often feeds are checked. |
| `RSS_BRIDGE_URL` | Oksskolten | - | RSS-Bridge private URL, makes feeds for sites without one. |
| `FLARESOLVERR_URL` | Oksskolten | - | FlareSolverr private URL. Clear it to turn FlareSolverr off. |
| `MEILI_MASTER_KEY` | Oksskolten | - | Meilisearch key, shared with the Meilisearch service. |
| `FETCH_CONCURRENCY` | Oksskolten | 5 | Feeds fetched in parallel. |
| `PARSE_MAX_THREADS` | Oksskolten | 2 | Worker threads for article extraction. |
| `FLARESOLVERR_CONCURRENCY` | Oksskolten | 0 | Max parallel FlareSolverr requests. 0 means no limit. |
| `PORT` | FlareSolverr | 8191 | Port FlareSolverr listens on. |
| `LOG_LEVEL` | FlareSolverr | info | Log level. |
| `PORT` | Meilisearch | 7700 | Port. |
| `MEILI_ENV` | Meilisearch | production | Run mode. |
| `MEILI_DB_PATH` | Meilisearch | /meili_data/data.ms | Index location on the volume. |
| `MEILI_HTTP_ADDR` | Meilisearch | [::]:7700 | Listen address (IPv6 for the private network). |
| `MEILI_LOG_LEVEL` | Meilisearch | WARN | Log level. |
| `MEILI_MASTER_KEY` | Meilisearch | - | Meilisearch master key (generated per deploy). |
| `MEILI_UPGRADE_DB` | Meilisearch | true | Upgrade the search database in place on boot after an image version bump. |
| `MEILI_NO_ANALYTICS` | Meilisearch | true | Turn off telemetry. |
| `PORT` | RSSBridge | 80 | Port nginx listens on. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Volume:** `/meili_data`

**Category:** Blogs

[View on Railway →](https://railway.com/deploy/oksskolten)
