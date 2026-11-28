# Deploy ByteStash | (Just Updated) Self-Hosted Code Snippet Manager, API Key + Login Locked From Boot on Railway

ByteStash self-hosted code snippet manager with REST API and MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bytestash-or-just-updated-self-hosted-co)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password and the API key are generated, sign-ups are closed before the first request, and the REST API and the MCP endpoint take the generated key. ByteStash is a self-hosted code snippet manager: store, tag, search and share snippets with syntax highlighting and multiple files per snippet.

This template runs one service, **bytestash** (Node.js and React with a built-in SQLite database), with the database on one volume mounted at `/data/snippets`. There is no separate database service to run.

**Locked from the first request.** A stock ByteStash has open registration and no account, so whoever opens the URL first registers and owns the instance. This template's image closes sign-ups, creates the `admin` account from `ADMIN_PASSWORD` at boot, installs `API_KEY` as a real API key, and refuses to start if either is empty. Add an `ADMIN_USERNAME` variable to change the username. Rotating either variable and redeploying applies the new value.

**What persists.** Snippets, accounts and API keys live on the volume at `/data/snippets`.

**Using the web interface.** Open the public URL and sign in as `admin` with the `ADMIN_PASSWORD` value from the service variables.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `bytestash` service)
- Private URL: `http://bytestash.railway.internal:8080`
- Credentials: the variable `API_KEY` on the `bytestash` service for the API; `ADMIN_PASSWORD` (username `admin`; add an `ADMIN_USERNAME` variable to change it) for the web login
- Auth: send the header `x-api-key: API_KEY_VALUE` (the value of the `API_KEY` variable) on every `/api/snippets` request; without a valid key the API answers `401`. The MCP endpoint at `/mcp` takes the same key as `Authorization: Bearer API_KEY_VALUE` or `x-api-key`
- Health: `GET /` returns 200 without credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bytestash | `ghcr.io/bon5co/bytestash-railway:1.6.2@sha256:df10930d753ec4a9f19b2337380522e3357f0410465e6aaa748e9c9ee1cf22f7` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/snippets`

**Category:** Other

[View on Railway →](https://railway.com/deploy/bytestash-or-just-updated-self-hosted-co)
