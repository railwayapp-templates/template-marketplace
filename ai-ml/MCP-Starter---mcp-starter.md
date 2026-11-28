# Deploy MCP Starter on Railway

Production-wired MCP server starter on FastAPI + SQLite.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mcp-starter)

## About

A production-wired MCP server starter: Python MCP SDK 2.3.0 (spec 2026-07-28) + FastAPI + a swappable notes store (SQLite by default, Postgres optional), exposed over Streamable HTTP at /mcp. One-click deploy on Railway; nothing in here is a demo stub — the tools read and write a real notes store, the resources serve real data, and anything not configured tells you so instead of crashing. Built to be molded: a ‘Make it yours’ guide shows how to add your own tools, resources, and prompts in minutes, and a fetch_json example tool shows how to wrap any external API.

Hosting MCP Starter on Railway runs a single FastAPI service built directly from the GitHub repository. Railway starts it with `uvicorn app.main:app --host 0.0.0.0 --port $PORT` and checks `GET /api/health` before a deploy completes. On startup the app creates its SQLite notes database and seeds three demo notes, so the MCP tools, resources, and prompt work immediately. No extra service is needed by default: the notes store is SQLite, with no pre-deploy command and no separate worker. Postgres is optional — add a Postgres service and set DATABASE_URL to switch the store. For persistent notes across redeploys, attach a volume at /app/data; otherwise the database lives in the container. Set MCP_ALLOWED_HOSTS and MCP_ALLOWED_ORIGINS to your exact public domain, optionally set MCP_AUTH_TOKEN for bearer auth, then generate a public domain to reach the API and the MCP endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mcp-starter-railway | [AdeelAhmedKhan/mcp-starter-railway](https://github.com/AdeelAhmedKhan/mcp-starter-railway) | Worker |

## Configuration

- **Start command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- **Healthcheck:** `/api/health`

**Category:** AI/ML · **Languages:** Python

[View on Railway →](https://railway.com/deploy/mcp-starter)
