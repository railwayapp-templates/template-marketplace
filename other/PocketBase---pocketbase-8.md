# Deploy PocketBase on Railway

Open source backend in one file: SQLite database, auth, files, admin UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pocketbase-8)

## About

[PocketBase](https://github.com/pocketbase/pocketbase) is an open source backend in a single binary: an embedded SQLite database with realtime subscriptions, user authentication, file storage and an admin dashboard.

This template runs the community `ghcr.io/muchobien/pocketbase:latest` image (PocketBase has no official image) with a volume at `/pb_data`, so the database and uploads survive redeploys. Set `PB_ADMIN_EMAIL` to your email when deploying: the superuser is created on start with the generated `PB_ADMIN_PASSWORD` (see the service variables). Then sign in at `/_/`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PocketBase | `ghcr.io/muchobien/pocketbase:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PB_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/pb_data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/pocketbase-8)
