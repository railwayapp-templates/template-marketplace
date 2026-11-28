# Deploy OpenTodo on Railway

Free, open-source to-do app you run on your own server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opentodo)

## About

OpenTodo is an open-source, local-first task manager. It replaces subscription task apps with one small container you own: the web app, the sync server and the database (SQLite) in a single image. Every device keeps a full copy, works offline and syncs when it is back.

This template runs the released OpenTodo image as one service with a volume on /data, where the database, attachments and backups live. Railway gives it an https address, which becomes OPENTODO_BASE_URL so passkeys, secure cookies and links work. The first person to open the address creates the owner account; the template generates a setup token for it, which you find in the service's Variables tab. Sign-up stays closed: the owner invites people.

If the first deploy fails with "OPENTODO_BASE_URL must be an absolute URL", the service has no public domain yet. Open the service's Settings, go to Networking, click Generate Domain with port 8080, then redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opentodoapp/opentodo:stable | `ghcr.io/opentodoapp/opentodo:stable` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Lets OpenTodo write to the volume: the image runs as a non-root user, and Railway's volumes are writable by root. |
| `OPENTODO_BASE_URL` | - | Asked once, when you create the owner account. Find it in this service's Variables tab. |
| `OPENTODO_SETUP_TOKEN` | (secret) | true lets anyone who can reach the address create an account. Otherwise the owner invites people. |
| `OPENTODO_ALLOW_SIGNUP` | false | Leave empty on Railway: its edge proxy is the only hop. |

## Configuration

- **Healthcheck:** `/healthz`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/opentodo)
