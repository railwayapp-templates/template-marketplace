# Deploy CodeX Docs | (Just Updated) Documentation Site and Wiki with Editor.js and REST API, Password Set at Boot, Data Survives Redeploys on Railway

CodeX Docs documentation site and wiki with Editor.js and REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/codex-docs-or-just-updated-documentation)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the editor password and the session secret are generated for you. CodeX Docs is an open-source documentation and wiki engine from the CodeX team. Pages are written in the Editor.js block editor, organised as a tree, and served as a clean public docs site with search, a sidebar and a table of contents, plus a JSON API for automation.

This template runs the official CodeX Docs image through a small wrapper (needed because upstream reads its settings only from YAML files), pinned by digest, with a volume on `/data` so pages and uploads survive redeploys. People use it as a self-hosted alternative to paid documentation hosting for product docs, team wikis and knowledge bases.

CodeX Docs is a single Node.js server that renders the public documentation and serves the editor and the API on one port. Upstream has no environment-variable configuration, so the wrapper writes `docs-config.yaml` at boot from two variables, `DOCS_PASSWORD` and `DOCS_SECRET`, both generated as Railway secrets at deploy time. Reading the docs needs no login. Anything that changes content needs the password: a browser signs in at `/auth`, which sets an `authToken` cookie, and every write call carries that cookie. The wrapper also makes the API answer `401` to a request without a valid cookie (upstream redirects to the login page instead).

State lives under `/data` on a Railway volume: the file database and uploaded images. Redeploys keep the same password, the same secret and the same pages. The first block of every page body must be a `header` block, which is how the editor starts a page and what the API enforces. Optional variables: `SITE_TITLE` (default `CodeX Docs`) sets the site title.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `codex-docs` service)
- Private URL: `http://codex-docs.railway.internal:8080`
- Credentials: the variables `DOCS_PASSWORD` and `DOCS_SECRET`, set on the `codex-docs` service (`DOCS_SECRET` signs the session token and is never sent by a client)
- Auth: sign in once with `POST /auth` (form fields `password` and `_csrf`, the token read from the `/auth` page) and send the returned `authToken` cookie on every write; reads of published pages are public
- Health: `GET /` returns 200 without credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| codex-docs | `ghcr.io/bon5co/codex-docs-railway:2.3.3@sha256:b3ae4f47adc04b6b1b58f479ad1b1e34f70543a696a2a7f3fa5b8e37cb21d4ed` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DOCS_SECRET` | (secret) |
| `DOCS_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/codex-docs-or-just-updated-documentation)
