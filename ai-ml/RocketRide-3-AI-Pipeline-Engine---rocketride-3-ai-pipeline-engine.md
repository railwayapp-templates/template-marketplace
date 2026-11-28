# Deploy RocketRide 3 AI Pipeline Engine on Railway

Self-hosted RocketRide engine for AI pipelines, webhooks and MCP, key-gated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rocketride-3-ai-pipeline-engine)

## About

RocketRide is an open-source AI pipeline engine with a C++ runtime: you build pipelines of LLMs, agents, parsers, vector stores and tools in VS Code or with its SDKs, and run them on the engine. This community template runs your own RocketRide 3 engine behind an API key, with a Qdrant vector database next to it.

The RocketRide engine is a server on port 5565. Clients connect over a WebSocket (VS Code extension, Python and TypeScript SDKs, CLI), AI assistants use its built-in MCP server at `/mcp`, and running pipelines receive data at webhook and chat endpoints on the same port. Each running pipeline is its own process; the Python packages a node needs are installed on first use. Without an API key the engine accepts any key, so this template generates one and refuses to start the engine without a valid key. Upstream's image ships the CUDA build of PyTorch for local-model nodes; on Railway, which has no GPUs, the template switches those nodes to the CPU build through the engine's own override files.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Qdrant | `qdrant/qdrant:v1.20.2@sha256:d277592721d2e3b73f9b797b53cf05e6a5bb2134f6d13fdbda4ca51782afbcac` | Database |
| RocketRide | [baranberkay96/rocketride-railway](https://github.com/baranberkay96/rocketride-railway) (branch: main) (root: /services/engine) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Qdrant | 6333 | Qdrant REST port (healthcheck); private network only. |
| `QDRANT__SERVICE__HOST` | Qdrant | :: | Listen on IPv4 and IPv6 (Railway private network). |
| `QDRANT__TELEMETRY_DISABLED` | Qdrant | true | Do not send anonymous usage statistics to Qdrant. |
| `QDRANT__STORAGE__STORAGE_PATH` | Qdrant | /qdrant/storage | Collections, on the volume. |
| `PORT` | RocketRide | 5565 | Engine port: WebSocket API, /mcp, webhook and chat endpoints (public domain and healthcheck). |
| `ROCKETRIDE_APIKEY` | RocketRide | - | API key every client sends (SDK, CLI, VS Code, MCP Bearer, webhooks). Generated; rr_ + 16-200 chars or the engine stays locked. |
| `ROCKETRIDE_LOG_LEVEL` | RocketRide | info | Engine log level (debug, info, warning, error). |
| `RR_PARAM_TOKEN_SECRET` | RocketRide | (secret) | Key that encrypts the secure parameters saved in pipelines. Generated; keep it, or saved secrets must be entered again. |
| `ROCKETRIDE_QDRANT_HOST` | RocketRide | - | Qdrant on the private network, for pipelines (the ROCKETRIDE_QDRANT_HOST reference, port 6333). |
| `ROCKETRIDE_COLLECTION_NAME` | RocketRide | rocketride | Default Qdrant collection for pipelines (the ROCKETRIDE_COLLECTION_NAME reference). |

## Configuration

- **Healthcheck:** `/readyz`
- **Volume:** `/qdrant/storage`
- **Healthcheck:** `/version`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML · **Tags:** rocketride, ai-pipelines, rag, agents, mcp · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/rocketride-3-ai-pipeline-engine)
