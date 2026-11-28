# Deploy MuleSoft ESB | (Just Updated) Mule 4 Runtime With Deploy API, Apps Survive Redeploys on Railway

MuleSoft ESB Mule 4 runtime with REST deploy API, apps persist on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mulesoft-esb-or-just-updated-mule-4-runt)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. The Mule 4 runtime comes up with an authenticated REST API for deploying and removing integration applications, a volume that keeps them across redeploys, and a public gateway to their HTTP endpoints. The contract below lists every address, variable name and one script that deploys a sample application and calls it.

MuleSoft ESB here is Mule Runtime Community Edition 4.12.0, the open-source Mule 4 engine for building integration flows between APIs, databases, queues and files. The Community Edition ships no deployment API (that is Anypoint Runtime Manager, an Enterprise product), so this template adds a small authenticated admin front beside the runtime.

This template runs one service from a wrapper image pinned by digest. It starts the Mule runtime and a small admin server on Railway's port. Applications are Mule archives built with `mule-maven-plugin` (the `-mule-application.jar` file); you send one with a single `PUT` and the runtime hot-deploys it, and a `DELETE` undeploys it. Applications are stored on the volume at `/data/apps`, so they come back after every redeploy. Applications declare their HTTP listener on port 8081 and are reachable through the public gateway at `/gateway/` followed by the listener path. The admin token `MULE_ADMIN_TOKEN` is generated for you at deploy time. The runtime keeps about 1.2 GB of memory in use when idle, so size the service for at least 2 GB.

### Agent contract

- Public URL: `MULE_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). Applications are served at `/gateway/` followed by the application's listener path.
- Private URL: `http://mule.railway.internal:8080` (also `MULE_PRIVATE_URL`) for the admin API and gateway; applications listen on `http://mule.railway.internal:8081` directly for other services in the project.
- Credentials: `MULE_ADMIN_TOKEN` (generated, 48 characters).
- Auth: send `Authorization: Bearer $MULE_ADMIN_TOKEN` on every `/admin/apps` call. `/health` and `/gateway/*` need no credentials (an application can add its own).
- Health: `GET /health` returns 200 with `{"status":"UP","runtime":"4.12.0"}`.
- Admin API: `GET /admin/apps` lists deployed application names, `PUT /admin/apps/{name}` deploys the request body as application `{name}` (name matches `[A-Za-z0-9_-]{1,64}`; a second `PUT` of the same name redeploys it), `DELETE /admin/apps/{name}` undeploys it.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mule | `ghcr.io/bon5co/mule-railway:latest@sha256:7c6cee5fdb256002188731ad53b4a046004aac489c2c0b96327599845d4ec583` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MULE_ADMIN_TOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/mulesoft-esb-or-just-updated-mule-4-runt)
