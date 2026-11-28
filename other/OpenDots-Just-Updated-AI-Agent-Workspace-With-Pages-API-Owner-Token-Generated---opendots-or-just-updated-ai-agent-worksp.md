# Deploy OpenDots | (Just Updated) AI Agent Workspace With Pages API, Owner Token Generated on Railway

OpenDots self-hosted AI agent workspace with pages API and SQLite

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opendots-or-just-updated-ai-agent-worksp)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the owner token is generated, the REST API is reachable with it as a bearer token, and your workspace (a SQLite database on a volume) survives redeploys. OpenDots is the open-source agent workspace from CopilotKit: spaces, pages and chat with AI teammates in one self-hosted web app, with a JSON API behind it.

This template runs one service, **opendots**, built from the upstream CopilotKit/OpenDots server (a Hono and SQLite server that also serves the web app) pinned to a source commit, wrapped as `ghcr.io/bon5co/opendots-railway` and pinned by digest. A volume at `/data` holds the SQLite database, so spaces and pages are kept across redeploys.

**No open workspace.** Every `/api` route requires `Authorization: Bearer OWNER_TOKEN`. The token is generated at deploy (48 characters) and the wrapper refuses to start with an empty or short one. The web app itself loads without it, and asks for the token to open the workspace.

**What the wrapper fixes for Railway.** The upstream image does not exist, so the wrapper builds the server from source. It sets the public origin from the generated domain (OpenDots checks the browser origin against `APP_ORIGIN`), listens on Railway's injected `PORT`, and chowns the root-owned volume for the unprivileged `node` user so writes reach disk.

**Optional model and Intelligence keys.** Chat with AI teammates needs a CopilotKit Intelligence key and an OpenAI key, which are yours and are not template variables. Add `INTELLIGENCE_API_KEY` and `OPENAI_API_KEY` as variables on the `opendots` service to enable it. Without them the workspace still runs and pages can be created and edited by hand and over the API.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `opendots` service)
- Private URL: `http://opendots.railway.internal:8080`
- Credentials: the variable `OWNER_TOKEN` on the `opendots` service
- Auth: send `Authorization: Bearer OWNER_TOKEN` on every `/api` call, with `Content-Type: application/json` on writes. A request with no token or a wrong token answers `401`.
- Health: `GET /` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opendots | `ghcr.io/bon5co/opendots-railway:0e706ab@sha256:db09d245d7514e8aaf341abe3bd73621e252903d3da35a8e3b20fdc514beeeab` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `OWNER_TOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/opendots-or-just-updated-ai-agent-worksp)
