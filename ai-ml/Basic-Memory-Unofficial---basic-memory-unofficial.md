# Deploy Basic Memory [Unofficial] on Railway

Open Source AI Memory &amp; Knowledge Base (MCP)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/basic-memory-unofficial)

## About

[Basic Memory](https://github.com/basicmachines-co/basic-memory), created by [Basic Machines](https://www.basicmachines.co/), is an open-source, local-first knowledge tool that gives AI assistants a persistent memory. Notes are plain Markdown files with observations and wikilink relations, indexed in SQLite and exposed to AI clients as MCP tools. This template runs it as a remote MCP server on Railway, protected by a bearer token, so Claude Code, Cursor, coding agents and bots can all share one memory from anywhere.

This is an unofficial community template, not affiliated with or endorsed by Basic Machines. It runs the open-source (AGPL-3.0) release unmodified. If you would rather have a managed service with sync, backups and mobile apps, see [Basic Memory Cloud](https://basicmemory.com).

The template deploys a single service built on the unmodified upstream `basic-memory` image. A small Go wrapper, `bmwrap`, is the container entrypoint. It prepares the Railway volume, starts Basic Memory on loopback as an unprivileged user, and serves a reverse proxy on the public port.

Upstream Basic Memory has no authentication on its HTTP endpoints. The proxy requires `Authorization: Bearer ` on every request except `GET /health`, so the public URL is safe to give to your MCP clients. Responses stream without buffering, which MCP requires. Your token is never passed on to the Basic Memory process.

Everything lives on one volume mounted at `/app/data`: your Markdown notes, the SQLite index (`memory.db`) and `config.json`. Redeploys and restarts keep all of it. The service shuts down gracefully on SIGTERM, so in-flight sessions drain on redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| basicmemory-railwayapp-templates | [evaloote/basicmemory-railwayapp-templates](https://github.com/evaloote/basicmemory-railwayapp-templates) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `AUTH_TOKEN` | (secret) | For proxy auth |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Languages:** Go, Dockerfile

[View on Railway →](https://railway.com/deploy/basic-memory-unofficial)
