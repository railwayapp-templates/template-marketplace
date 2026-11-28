# Deploy Open Notebook | (Just Updated) NotebookLM Alternative With REST API, Password and Encryption Key Generated on Railway

Open Notebook NotebookLM alternative: AI research notebooks, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-notebook-or-just-updated-notebooklm)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the password, the encryption key and the database password are generated, SurrealDB is wired in, and uploads, podcasts and the database sit on volumes. Open Notebook is an open-source, self-hosted alternative to Google NotebookLM: notebooks of sources (PDF, web pages, audio, video, text), chat and search over them with the LLM provider of your choice, notes, and podcast generation, behind a web UI and a REST API.

This template runs two services: **open-notebook** (the web UI and REST API on one public domain, with a volume at `/app/data` holding uploads, podcasts and caches) and **surrealdb** (SurrealDB 2 on the private network with a volume at `/data`). Notebooks, sources, notes and chat history survive redeploys.

**Never open, never half configured.** Upstream starts with authentication off unless you set a password, and ships an example encryption key for the provider credentials it stores. This template generates `OPEN_NOTEBOOK_PASSWORD` (32 characters) and `OPEN_NOTEBOOK_ENCRYPTION_KEY` (48 characters), and the wrapper refuses to start with a password under 12 characters or a key under 16. Keep the encryption key: provider API keys saved in Settings are encrypted with it, so changing it makes them unreadable.

**What the wrapper fixes for Railway.** Upstream's supervisor starts the Next.js frontend on a hard-coded port 8502; the wrapper moves it onto Railway's injected `PORT`, because Railway's healthcheck dials that port and not the domain's target port. It waits for SurrealDB before the API starts, since the two services boot in any order. The database user, namespace and name are baked into the image, so they are not form fields. Upstream is Open Notebook 1.15.1, pinned by digest.

**Using it.** Open `https://YOUR_DOMAIN`, sign in with `OPEN_NOTEBOOK_PASSWORD`, then add an LLM provider under Settings (OpenAI, Anthropic, Google, Ollama and others) before chatting or generating podcasts. The REST API is under `/api` with interactive docs at `/docs`. The template needs no provider key to deploy; it needs one to answer questions.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `open-notebook` service; the REST API is under `/api`)
- Private URL: `http://open-notebook.railway.internal:8080`
- Credentials: the variable `OPEN_NOTEBOOK_PASSWORD` on the `open-notebook` service (the web UI takes the same value as its password)
- Auth: `Authorization: Bearer $OPEN_NOTEBOOK_PASSWORD` on every `/api` route. A request with no credentials, or with a wrong password, answers `401`, for reads and for writes alike. `/api/config` is open on purpose, it is the health endpoint.
- Health: `GET /api/config` returns 200 once the frontend and the API are both up (the first boot migrates the database, a minute or two)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| surrealdb | `surrealdb/surrealdb:v2.7.0@sha256:e5d7387e3727bbe2f7cd6d869e48cd34777272258572ead37c9656b25f745723` | Database |
| open-notebook | `ghcr.io/bon5co/open-notebook-railway:1.15.1@sha256:56e36572f2b0148794c3f39d2b92dfcf673bc6ec0782a305925d36a2dab97239` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SURREAL_PASSWORD` | (secret) |
| `OPEN_NOTEBOOK_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/surreal start --log info --user root --bind [::]:8000 rocksdb:/data/mydatabase.db`
- **Volume:** `/data`
- **Healthcheck:** `/api/config`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-notebook-or-just-updated-notebooklm)
