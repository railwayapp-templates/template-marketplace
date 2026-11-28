# Deploy Junctio | (Just Updated) MCP Gateway, One Endpoint for All MCP Servers, Admin Token Set on Railway

Junctio MCP gateway: one endpoint for many MCP servers, REST API, API keys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/junctio-or-just-updated-mcp-gateway-one-)

## About

**Built for an LLM agent to deploy and use.** There is no setup form and nothing to fill in: the admin token is generated at deploy time, and the contract below lists every address, variable name and one script that creates an MCP endpoint, attaches a server to it and calls a tool through it.

Junctio is a self-hosted MCP gateway. You register your MCP servers once (stdio, HTTP or SSE), group them into namespaces, and publish each namespace as one authenticated endpoint at `/mcp/` plus the endpoint slug. Every client, such as Claude Code, Codex, Cursor or a custom agent, connects to that one URL instead of configuring each server by hand. It prefixes tool names per server, supports API keys and OAuth, and has a REST API and web UI.

This template runs one service, the official `ghcr.io/k2so-dev/junctio` 0.2.6 image pinned by digest. State is a SQLite database in `/data` on an attached volume, so servers, namespaces, endpoints and API keys survive redeploys. The volume is root-owned on Railway, so the start command fixes ownership and then drops to the image's own user before launching the gateway.

`JUNCTIO_ADMIN_TOKEN` is the headless admin credential for `/api/v1/*`, and it is also what is required to choose the web UI admin password on a fresh install, so a stranger who finds the URL first cannot claim the instance. `JUNCTIO_SECRET` encrypts stored upstream credentials; keep it stable. Both are generated per deploy and stay the same across redeploys.

Stdio servers run inside this container. Use the `bunx` runtime for npm packages: the `npx` runtime fails on this image because its bundled npm cannot load its own cache module (`Class extends value undefined`). Stdio servers need outbound network access from the service and the first start of a server pays its download time. `JUNCTIO_TRUST_PROXY` is left off on purpose: on Railway the right-most `x-forwarded-for` entry is the edge hop, which changes per request, so trusting it would make the login rate limit useless.

### Agent contract

- Public URL: `JUNCTIO_BASE_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). Web UI at `/`, REST API at `/api/v1/`, endpoints at `/mcp/` plus the endpoint slug.
- Private URL: `http://junctio.railway.internal:8080`, exposed as `JUNCTIO_PRIVATE_URL`.
- Credentials: `JUNCTIO_ADMIN_TOKEN` (admin) and `JUNCTIO_SECRET` (encryption key, not for clients). Client API keys start with `jn_` and are minted through the REST API.
- Auth: admin calls send `Authorization: Bearer` followed by the admin token. MCP clients send `Authorization: Bearer` followed by an API key, or `X-API-Key`. Anonymous API calls get `401`.
- Health: `GET /health` returns 200 without credentials.
- Protocol: Streamable HTTP, stateless. A new endpoint accepts MCP revision `2026-07-28` and sends it in the request `_meta`, plus `Mcp-Method` and, for named calls, `Mcp-Name` headers.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| junctio | `ghcr.io/k2so-dev/junctio:0.2.6@sha256:2fdd95f574744aa25aba8a33db4bdf6389b6d2b2d3d86c71c682cb0674e793d3` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JUNCTIO_SECRET` | (secret) |
| `JUNCTIO_ADMIN_TOKEN` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBib290IGZvciBKdW5jdGlvIChzZWxmLWhvc3RlZCBNQ1AgZ2F0ZXdheSkuIFJ1bnMgYXMgcm9vdCwgZHJvcHMgdG8gdWlkIDEwMDAxLgojCiMgVGhlIGltYWdlIHJ1bnMgYXMgdGhlIGp1bmN0aW8gdXNlciAodWlkIDEwMDAxKSBhbmQga2VlcHMgaXRzIFNRTGl0ZSBkYXRhYmFzZSBpbiAvZGF0YS4gUmFpbHdheQojIG1vdW50cyB0aGUgdm9sdW1lIHJvb3Qtb3duZWQsIHNvIHRoZSBnYXRld2F5IGNhbm5vdCB3cml0ZSB0aGVyZTogdGhpcyBzY3JpcHQgY2hvd25zIC9kYXRhIGFuZAojIHRoZW4gZHJvcHMgcHJpdmlsZWdlcyB3aXRoIHNldHByaXYuIFRoZSBpbWFnZSdzIG93biBFTlRSWVBPSU5UICh0aW5pKSBpcyByZXBsYWNlZCBieSBhIHN0YXJ0CiMgY29tbWFuZCwgc28gdGluaSBpcyBuYW1lZCBoZXJlIGFnYWluLgojCiMgTGl0ZXJhbHMgdGhhdCBhIHRlbXBsYXRlIHZhcmlhYmxlIGNhbm5vdCBjYXJyeSAoYSBsaXRlcmFsIGRlZmF1bHQgcHVibGlzaGVzIGFzIGEgYmxhbmsgcmVxdWlyZWQKIyBmaWVsZCkgbGl2ZSBoZXJlLiBKVU5DVElPX1RSVVNUX1BST1hZIHN0YXlzIGF0IGl0cyBkZWZhdWx0IChmYWxzZSk6IGl0IGtleXMgdGhlIHJhdGUgbGltaXRlciBvbiB0aGUKIyByaWdodC1tb3N0IHgtZm9yd2FyZGVkLWZvciBlbnRyeSwgd2hpY2ggb24gUmFpbHdheSBpcyB0aGUgZWRnZSBob3AgYW5kIHJvdGF0ZXMgcGVyIHJlcXVlc3QuCnNldCAtZXUKCjogIiR7SlVOQ1RJT19TRUNSRVQ6P0pVTkNUSU9fU0VDUkVUIG11c3QgYmUgc2V0fSIKOiAiJHtKVU5DVElPX0FETUlOX1RPS0VOOj9KVU5DVElPX0FETUlOX1RPS0VOIG11c3QgYmUgc2V0fSIKClZPTD0vZGF0YQpta2RpciAtcCAiJFZPTCIgL2NhY2hlL3RtcCAvY2FjaGUvbnBtIC9jYWNoZS9idW4gL2NhY2hlL3V2IC9jYWNoZS91di1weXRob24gL2NhY2hlL3NoYXJlCmNob3duIC1SIDEwMDAxOjEwMDAxICIkVk9MIiAvY2FjaGUKCmVjaG8gImp1bmN0aW8gYm9vdDogdWlkPSQoaWQgLXUpIGRhdGFfb3duZXI9JChzdGF0IC1jICV1OiVnICIkVk9MIikgZGF0YV93cml0YWJsZV9hZnRlcl9jaG93bj15ZXMgcG9ydD0ke1BPUlQ6LTMwMDB9IgoKZXhwb3J0IEhPU1Q9MC4wLjAuMApleHBvcnQgUE9SVD0iJHtQT1JUOi0zMDAwfSIKY2QgL2FwcApleGVjIHNldHByaXYgLS1yZXVpZCAxMDAwMSAtLXJlZ2lkIDEwMDAxIC0tY2xlYXItZ3JvdXBzIFwKICAvdXNyL2Jpbi90aW5pIC0tIGJ1biBhcHBzL2dhdGV3YXkvc3JjL2NsaS9pbmRleC50cyBzZXJ2ZQo= | base64 -d > /tmp/boot.sh; exec /bin/sh /tmp/boot.sh'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/junctio-or-just-updated-mcp-gateway-one-)
