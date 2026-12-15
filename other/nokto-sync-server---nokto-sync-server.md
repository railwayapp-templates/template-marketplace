# Deploy nokto-sync-server on Railway

Your own Nokto Sync Server, with Postgres and a photo volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nokto-sync-server)

## About

Nokto is a private notes app that keeps a full offline copy of every Note on each Device.
A Sync Server keeps those Devices in step, and it stores only encrypted data, so it can never read your Notes, whoever runs it.
This template runs your own Sync Server on Railway, so your Notes sync through a server you control instead of Nokto Cloud.

The template deploys the Sync Server's container image from GitHub's container registry, a Railway Postgres database, and a volume for encrypted photos.
Railway gives the server an https address on `up.railway.app`, which is all Nokto needs: no computer of your own, no Docker, and no domain name.
The server creates its tables when it starts, and Railway checks `/health` before it sends traffic to a new deployment.
Railway generates the database password for each deployment, and the template holds no other secret.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Nokto | `ghcr.io/eppler-software/nokto-sync-server:0.7.1` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Nokto | 8080 | The port the server listens on, where the public domain and health check reach it. |
| `DATABASE_URL` | Nokto | - | The Postgres database, reached over Railway's private network. Railway generates its password for each deployment. |
| `PHOTO_DIRECTORY` | Nokto | /photos | The folder on the photos volume where the server keeps encrypted photos. |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/photos`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/nokto-sync-server)
