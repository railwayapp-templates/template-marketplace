# Deploy Trilium Notes | (Just Updated) Self-Hosted Note Taking and Knowledge Base, Password and API Generated on Railway

Trilium Notes self-hosted note taking app, knowledge base with REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/trilium-notes-or-just-updated-self-hoste)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the owner password is generated, the database is created before the public address opens, and everything sits on a volume. Trilium Notes is a self-hosted hierarchical note-taking app and personal knowledge base: nested notes, rich text and Markdown, code notes, relations, attachments, scripting and a REST API (ETAPI), a free alternative to hosted note services.

This template runs one service, **trilium**: the upstream Trilium Notes (TriliumNext) v0.107.0 image, pinned by digest, through a thin wrapper, with a volume at `/home/node/trilium-data` that holds the SQLite database, attachments, configuration and session secret. One public domain serves the web app and the API. The listener is on Railway's injected `PORT`, and the healthcheck is `GET /`.

**What the wrapper fixes.** A fresh upstream Trilium has no database and no password, and the first visitor to its public address gets to create both: whoever finds the new domain first owns the instance. The wrapper creates the database and sets the owner password from the `ADMIN_PASSWORD` variable on a loopback-only listener, stops that server, and only then opens the public listener, so there is never a moment when a stranger can claim it. It also hands the root-owned volume to the app user, trusts Railway's proxy so client addresses and HTTPS are read correctly, and adds an IPv6 front on the same port for Railway's private network.

**Using it.** Open the domain and enter `ADMIN_PASSWORD` to use the web app. For an agent, `POST /etapi/auth/login` with the password returns an ETAPI token; send it in the `Authorization` header to create, read, update and delete notes, branches, attributes and attachments under `/etapi`. The owner password is set once, on first boot: changing `ADMIN_PASSWORD` afterwards does not change it, and a request to set a new password on a running instance is ignored. To change it, use Options in the web app. Keep the volume: it is the whole instance.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `trilium` service); the API is under `/etapi`
- Private URL: `http://trilium.railway.internal:8080` (IPv4 and IPv6)
- Credentials: the variable `ADMIN_PASSWORD` on the `trilium` service is the owner password for the web login and for `POST /etapi/auth/login`
- Auth: `POST /etapi/auth/login` with `{"password": "ADMIN_PASSWORD value"}` returns `{"authToken": "..."}`; send it as `Authorization: AUTHTOKEN` on every other `/etapi/*` call. A write with no token answers 401, a write with a wrong token answers 401, a wrong password answers 401, and the database cannot be re-created or the password replaced by a stranger (`/api/setup/new-document` answers 401).
- Health: `GET /api/health-check` returns 200 with `{"status":"ok"}`

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| trilium | `ghcr.io/bon5co/trilium-railway:0.107.0@sha256:71e1eb5d50c259157449caab397bf286691a0c93a579107489783f1583e1c583` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/trilium-data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/trilium-notes-or-just-updated-self-hoste)
