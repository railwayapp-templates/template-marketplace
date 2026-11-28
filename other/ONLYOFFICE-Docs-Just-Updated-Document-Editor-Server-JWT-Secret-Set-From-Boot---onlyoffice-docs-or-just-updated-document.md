# Deploy ONLYOFFICE Docs | (Just Updated) Document Editor Server, JWT Secret Set From Boot on Railway

ONLYOFFICE Docs editing server for Nextcloud and Seafile, JWT secret preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/onlyoffice-docs-or-just-updated-document)

## About

**Built for an LLM agent to deploy and use.** There is nothing to fill in: the JWT secret is generated at deploy time, JWT is on, all state sits on one volume, and the contract below lists every URL and variable name with one script that checks health, auth and a signed API call.

ONLYOFFICE Docs is a document editing server: it opens, edits and converts word processor, spreadsheet and presentation files in the browser, and it is the editor behind the ONLYOFFICE connectors for Nextcloud, Seafile, ownCloud and others. This template runs ONLYOFFICE Docs Community Edition 10.0 as one service, with the converter embedded, so it needs no database, Redis or RabbitMQ.

This template runs one service, built from the official **onlyoffice/documentserver** `10.0.0.1` image (pinned by digest) in the public wrapper [bon5co/onlyoffice-railway](https://github.com/bon5co/onlyoffice-railway), with the volume at `/data`. The wrapper makes nginx listen on the port Railway injects, moves the image's state directories (`/var/lib/onlyoffice`, `/var/www/onlyoffice/Data`, custom fonts) onto the volume so they survive redeploys, and fixes the ownership of the root-owned mount for the service user.

JWT is on and the secret is the generated variable `JWT_SECRET`, so a stranger who finds the URL cannot call the command or conversion API: an unsigned request gets `{"error":6}`. A connector such as Nextcloud or Seafile is configured with the public URL and the same secret. `ALLOW_PRIVATE_IP_ADDRESS` is on, so the server can fetch files from storage on the Railway private network, for example `http://nextcloud.railway.internal`. The welcome page is off. The Community Edition accepts about 20 simultaneous editing connections and is licensed AGPL.

### Agent contract

- Public URL: `https://`, on the `onlyoffice` service (set `OO_URL` to it, no trailing slash)
- Private URL: `http://onlyoffice.railway.internal:8080`
- Credentials: the secret is in `JWT_SECRET` (on the `onlyoffice` service)
- Auth: API calls carry `Authorization: Bearer` plus an HS256 JWT signed with `JWT_SECRET`, whose payload is the JSON request body; connectors take the same value as their JWT secret and `Authorization` as the JWT header
- Health: `GET /healthcheck` returns 200 with the body `true`, no credentials (about 1 to 2 minutes after start)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| onlyoffice | `ghcr.io/bon5co/onlyoffice-railway:10.0.0.1@sha256:1a4b0073a0423989a7d526e36331aff0e3357b29d291b03a22a9e39151ea1bc4` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JWT_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/onlyoffice-docs-or-just-updated-document)
