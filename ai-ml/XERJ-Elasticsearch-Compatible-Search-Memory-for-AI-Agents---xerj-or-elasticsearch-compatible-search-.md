# Deploy XERJ | Elasticsearch-Compatible Search & Memory for AI Agents on Railway

Search, vector kNN and agent memory in one Rust binary, ES-compatible.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/xerj-or-elasticsearch-compatible-search-)

## About

XERJ is an open-source search engine built for AI agents, shipped as a single Rust binary. It speaks the Elasticsearch 8.x REST API, so existing Elasticsearch clients connect unchanged, and it adds semantic search, kNN vector search, hybrid retrieval and namespaced long-term memory, with no JVM and no separate vector database.

This template runs the official XERJ and Caddy releases, each pinned by version and checksum, as one service with a Railway volume at `/data` for indices and the write-ahead log. Railway serves it over HTTPS and routes the public domain through Caddy to the Elasticsearch-compatible API on port 9200.

A bare XERJ deploy is unusable or unsafe on Railway in four ways, and this template fixes all four. XERJ binds to loopback by default, so the template keeps it there and puts Caddy in front on Railway's port: nothing reaches XERJ except through Caddy, and API-key authentication stays on. XERJ's web console has its own setup and sign-in pages that do not use the API key, so Caddy answers 404 for everything under `/_xerj-console`. XERJ writes its admin key to a file and never prints it, so the template generates `XERJ_ADMIN_KEY` as a variable you can read in your Variables tab (change it and redeploy to rotate). XERJ ignores `$PORT`, so the entrypoint writes the port into its config on every boot. The health check uses `/health/ready`, and Railway's stop signal reaches XERJ, so it flushes to the volume before exiting.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| xerj | [jean82290/xerj-railway](https://github.com/jean82290/xerj-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9200 | Port of the Elasticsearch-compatible API that Railway routes public traffic to. Keep 9200. |
| `XERJ_ADMIN_KEY` | - | Admin API key, generated for you (64 hex characters). Send it as Authorization: ApiKey <key>. Change it and redeploy to rotate. |
| `XERJ_EMBED_MODE` | lexical | Embedding backend: lexical (default, light) or neural (built-in MiniLM model, ~90 MB download, more RAM). Choose before indexing. |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/xerj-or-elasticsearch-compatible-search-)
