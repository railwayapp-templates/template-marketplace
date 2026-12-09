# Deploy AutoMem | (Just Updated) Self-Hosted AI Agent Memory, MCP Memory Server For Claude Code on Railway

AutoMem self-hosted AI agent memory: MCP server, FalkorDB graph, Qdrant

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/automem-or-just-updated-agent-memory-tha)

## About

AutoMem is a self-hosted AI agent memory service for coding agents such as Claude Code, Codex CLI, Cursor and Cline. It stores what your agents learn as a knowledge graph (FalkorDB) plus a vector index (Qdrant), and serves recall over a REST API and an MCP memory server bridge, so an agent can remember decisions, preferences and project facts across sessions and across tools. This template deploys all four services with the deploy form empty: the API token, the admin token and the graph password are generated.

This template runs four services: the AutoMem API, the FalkorDB graph store on a volume, Qdrant on a volume, and the MCP bridge your agent connects to. The AutoMem image follows the 0.16 line, Qdrant follows the v1 line and FalkorDB follows the v4 line, each rebuilt or re-pulled on redeploy so patch releases arrive without a template change. FalkorDB stays on v4 on purpose: its `latest` tag moved to the 6.0 engine in September 2026 and a volume written by 4.x does not load on it, and AutoMem's own docs say to stay on a `v4.x` tag. Two things about a hosted AutoMem are easy to get wrong, and this packaging fixes both.

**Embeddings.** With no hosted embedding key, AutoMem falls back to a local model, `BAAI/bge-large-en-v1.5`, about 1.2 GB, which the stock image downloads at container start into a path that is not on a volume, so the download repeats on every deploy. If that download fails, AutoMem's provider chain falls through one more step to a placeholder provider that returns `random.Random(sha256(text))` vectors: stores succeed, recalls succeed, `/health` reports `healthy`, and the results are noise. This image bakes the model in at build time (outside any mount, so the volume cannot hide it) and pins the provider to the local model, which raises rather than degrading silently.

**Graph authentication.** The FalkorDB image does not read `FALKOR_PASSWORD`; only `REDIS_ARGS` reaches `redis-server`. A template that generates a password and passes it to the API still boots a graph database that logs "Redis does not require authentication" and answers any client that can reach it. This image appends `--requirepass` itself and refuses to boot without a password. It also disables the bundled Next.js graph browser, which upstream starts by default.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `automem` service; the `mcp-automem` service has its own domain for MCP clients)
- Private URL: `http://automem.railway.internal:8080`
- Credentials: the variables `AUTOMEM_API_TOKEN` (every endpoint except `/health`) and `ADMIN_API_TOKEN` (admin endpoints such as `/backup`), set on the `automem` service
- Auth: send `Authorization: Bearer AUTOMEM_API_TOKEN` (or `X-API-Key`). Without it every endpoint except `/health` answers `401`; admin endpoints also need the `X-Admin-Token` header
- Health: `GET /health` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| qdrant | `qdrant/qdrant:v1` | Database |
| falkordb | `ghcr.io/bon5co/automem-railway-falkordb:v4` | Database |
| mcp-automem | `ghcr.io/verygoodplugins/mcp-automem:0.16` | Web service |
| automem | `ghcr.io/bon5co/automem-railway:0.16` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `FALKOR_PASSWORD` | falkordb | (secret) |
| `AUTOMEM_API_TOKEN` | mcp-automem | (secret) |
| `ADMIN_API_TOKEN` | automem | (secret) |
| `AUTOMEM_API_TOKEN` | automem | (secret) |
| `FALKORDB_PASSWORD` | automem | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'QDRANT__SERVICE__HOST=:: exec ./entrypoint.sh'`
- **Volume:** `/qdrant/storage`
- **Volume:** `/var/lib/falkordb/data`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/automem-or-just-updated-agent-memory-tha)
