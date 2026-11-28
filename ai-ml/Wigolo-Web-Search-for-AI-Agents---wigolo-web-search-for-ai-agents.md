# Deploy Wigolo Web Search for AI Agents on Railway

Self-hosted web search, fetch & crawl for AI agents via MCP and REST

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wigolo-web-search-for-ai-agents)

## About

[Wigolo](https://github.com/KnockOutEZ/wigolo) is "the web for your AI coding agent": a self-hosted search, fetch, crawl and extraction engine with on-device ranking and embeddings. It exposes everything as a **remote MCP server** (StreamableHTTP + SSE) and a **REST API with an OpenAPI contract**, so Claude Code, Cursor, Codex, n8n, LangChain, CrewAI, LlamaIndex or your own services can search and read the web without per-query search-API fees.

This template runs the official `ghcr.io/knockoutez/wigolo` image in HTTP server mode (`wigolo serve`) on port 3333 with:

- a persistent volume at `/data` for the model cache, browser engine and page cache
- a randomly generated **`WIGOLO_API_TOKEN`** — Wigolo is fail-closed, so every MCP/REST request must send `Authorization: Bearer YOUR_TOKEN` (only `/health` is open, for the Railway healthcheck)
- a public HTTPS domain

**After deploy:**
1. Copy `WIGOLO_API_TOKEN` from the service's *Variables* tab.
2. MCP clients: add a remote MCP server at `https://YOUR-RAILWAY-DOMAIN/mcp` with header `Authorization: Bearer YOUR_TOKEN` (legacy clients: `/sse`).
3. REST: `POST https://YOUR-RAILWAY-DOMAIN/v1/search` with a JSON body like `{"query": "..."}`; the full contract is at `/openapi.json`.

The first requests are slower while models and the browser engine download into the volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wigolo | `ghcr.io/knockoutez/wigolo:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `WIGOLO_API_TOKEN` | (secret) |

## Configuration

- **Start command:** `node dist/index.js serve --host 0.0.0.0 --port 3333`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/wigolo-web-search-for-ai-agents)
