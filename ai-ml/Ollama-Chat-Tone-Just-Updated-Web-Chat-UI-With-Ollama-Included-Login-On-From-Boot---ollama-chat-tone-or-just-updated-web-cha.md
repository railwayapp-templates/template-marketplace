# Deploy Ollama Chat Tone | (Just Updated) Web Chat UI With Ollama Included, Login On From Boot on Railway

Ollama Chat Tone web chat UI for Ollama LLMs, login on, model preloaded

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ollama-chat-tone-or-just-updated-web-cha)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. Ollama, the chat UI, the admin login and a preloaded model all come up together, and the contract below lists every address, variable name and one script that logs in and sends a chat message through the stack.

Ollama Chat Tone is a small Go web chat client for Ollama. It has a local login with admin approval for new accounts, per-user conversation history in SQLite, streaming replies, a model picker and an installable progressive web app.

This template runs two services. `ollama` is Ollama itself in a wrapper image, pinned by digest: it listens on IPv4 and IPv6, sizes its thread pool to the container's CPU quota (CPU inference is slow without that), and pulls `llama3.2:1b` in the background on first boot. `ollama-chat-tone` is the author's published image, pinned by digest, started with local login switched on: a single admin account `admin` whose secret is `BASIC_AUTH_PASSWORD`, generated for you at deploy time, and a generated `SESSION_SECRET`. Both services have a volume (`/root/.ollama` for model weights, `/data` for the chat database), so models, accounts and conversations survive redeploys. The Ollama API is only reachable on the project's private network; only the chat UI has a public domain. The first reply is slow until the model finishes downloading; `GET /api/models` lists it once it is ready.

### Agent contract

- Public URL: `CHAT_PUBLIC_URL` (`https://` plus the chat service's `RAILWAY_PUBLIC_DOMAIN`). It serves the UI at `/` and the JSON API at `/api/models` and `/api/chat`.
- Private URL: `http://ollama-chat-tone.railway.internal:8080` (also `CHAT_PRIVATE_URL`). Ollama itself is at `http://ollama.railway.internal:11434`, private only.
- Credentials: `BASIC_AUTH_PASSWORD` (generated, 32 characters; the username is `admin`) and `SESSION_SECRET` (generated, signs session cookies).
- Auth: `POST /auth/login` with form fields `username` and `password` sets a session cookie; every other route except `GET /healthz` and the static assets needs that cookie. Unauthenticated requests are redirected (302) to `/auth/login`.
- Health: `GET /healthz` returns 204 without credentials.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ollama-chat-tone | `billnice250/chattone:latest@sha256:2e541c97bbb5ed301abc1545e84f2fe2a12ebde07861aabfc85e50531a800fca` | Web service |
| ollama | `ghcr.io/bon5co/ollama-railway:latest@sha256:3dda6341c2be50afdb36678d992a6ac3e2a4af2429b27068e4a1b8c5a0d0cf78` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SESSION_SECRET` | (secret) |
| `BASIC_AUTH_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'export BASIC_AUTH_USER=admin DEFAULT_MODEL=llama3.2:1b OLLAMA_TIMEOUT=10 DB_PATH=/data/app.db OPEN_BROWSER=false; exec /app/server'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/root/.ollama`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ollama-chat-tone-or-just-updated-web-cha)
