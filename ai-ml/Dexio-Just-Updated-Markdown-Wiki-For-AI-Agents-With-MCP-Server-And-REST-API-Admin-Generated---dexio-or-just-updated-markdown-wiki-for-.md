# Deploy Dexio | (Just Updated) Markdown Wiki For AI Agents With MCP Server And REST API, Admin Generated on Railway

Dexio markdown wiki for AI agents with MCP server, REST API and volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dexio-or-just-updated-markdown-wiki-for-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the administrator password and the signing key are generated, the administrator account is created at first boot, and every page and attachment survives redeploys on a volume. Dexio is an open-source markdown wiki that people and AI agents share, with a built-in MCP server at `/mcp`, a link graph, page history and search.

This template runs one service from the upstream Dexio image (version 1.0.0), pinned by digest. The server keeps its pages in SQLite at `/data/dexio.db` and attachments in `/data/files`, both on the one volume mounted at `/data`. Railway mounts a volume owned by root while the image runs as an unprivileged user, so the start command fixes the ownership of `/data` and then runs the server as that user; without it the database would not be writable.

**No default login.** The administrator is created at first boot from the generated `DEXIO_ADMIN_PASSWORD` with the email `DEXIO_ADMIN_EMAIL` (admin at the service's public domain). Dexio is a multi-user wiki, so its sign-up page stays open on a public domain: a person who registers gets a separate workspace of their own and never sees the administrator's pages.

**What the template fixes for Railway.** The server listens on Railway's injected `PORT`, which is also the port the healthcheck dials, and the public address is set from the service domain so shared links point at the right host. The signing key is generated once and stays stable across redeploys.

**Using it.** Open the service domain, sign in with `DEXIO_ADMIN_EMAIL` and `DEXIO_ADMIN_PASSWORD` (read them from the `dexio` service variables), then start writing. For an agent, mint an API key with the call below and point an MCP client at `/mcp`.

### Agent contract

- Public URL: `https://RAILWAY_SERVICE_DEXIO_URL` (the generated domain of the `dexio` service, also the part of `DEXIO_ADMIN_EMAIL` after the at sign)
- Private URL: `http://dexio.railway.internal:8080`
- Credentials: the variable `DEXIO_ADMIN_PASSWORD` on the `dexio` service
- Login name: the variable `DEXIO_ADMIN_EMAIL` on the `dexio` service (a public identifier, admin at the service domain, not a secret)
- Auth: `POST /login` with form fields `email` and `password` sets a session cookie; with that cookie `POST /api/v1/connect` with `{"client":"other"}` returns the API key `dxk_...` inside the `html` field of the answer. The MCP server at `/mcp` takes it as `Authorization: Bearer KEY` (JSON-RPC over HTTP, send `Accept: application/json, text/event-stream`); every write tool also needs an `agent` argument naming the caller. HTTP Basic with the administrator email and password works on `/api/v1/me`. A request with no key or a wrong one answers `401`, so `write without key: 401`.
- Health: `GET /healthz` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dexio | `ghcr.io/dexio-wiki/dexio:1.0.0@sha256:8124288b59d08f39debd9f3ea88edb8d93303e609d00aff58c93d25566cca5b3` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DEXIO_SECRET_KEY` | (secret) |
| `DEXIO_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'echo ZXhwb3J0IERFWElPX0RCPS9kYXRhL2RleGlvLmRiIERFWElPX0ZJTEVTX0RJUj0vZGF0YS9maWxlcwpta2RpciAtcCAiJERFWElPX0ZJTEVTX0RJUiIKIyB0aGUgdm9sdW1lIGlzIG1vdW50ZWQgb3duZWQgYnkgcm9vdDsgdGhlIGFwcCBydW5zIGFzIDEwMDAxOjk5OQpbICIkKHN0YXQgLWMgJXUgL2RhdGEpIiA9IDEwMDAxIF0gfHwgY2hvd24gLVIgMTAwMDE6OTk5IC9kYXRhCmVjaG8gImRleGlvOiBkYXRhIG93bmVyPSQoc3RhdCAtYyAldTolZyAvZGF0YSkgcG9ydD0ke1BPUlQ6LTgwODB9IGFkbWluPSRERVhJT19BRE1JTl9FTUFJTCIKZXhlYyBzZXRwcml2IC0tcmV1aWQ9MTAwMDEgLS1yZWdpZD05OTkgLS1jbGVhci1ncm91cHMgZGV4aW8gc2VydmUgLS1ob3N0IDAuMC4wLjAgLS1wb3J0ICIke1BPUlQ6LTgwODB9Ig== | base64 -d > /tmp/boot.sh; exec sh /tmp/boot.sh'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/dexio-or-just-updated-markdown-wiki-for-)
