# Deploy Etherpad on Railway

Self-hosted real-time collaborative document editor

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/etherpad-1)

## About

[Etherpad](https://github.com/ether/etherpad) is a self-hosted, real-time collaborative editor: several people edit the same document at once and see each other's changes as they type.

This template runs the official `etherpad/etherpad` image with a persistent volume at `/opt/etherpad-lite/var`, so pads and their history survive redeploys. Pads are stored in Etherpad's built-in file database, which is fine for personal and small-team use. Anyone who opens the URL can create and edit pads, so share the link only with people you trust.

A password for the admin panel is generated for you: open the service in Railway, go to Variables and read `ADMIN_PASSWORD`. Sign in at `/admin` as the user `admin` to manage plugins and settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Etherpad | `etherpad/etherpad:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/etherpad-lite/var`

**Category:** Other

[View on Railway →](https://railway.com/deploy/etherpad-1)
