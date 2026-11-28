# Deploy Gogs on Railway

Painless self-hosted Git service with issues, wiki and pull requests

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gogs)

## About

[Gogs](https://github.com/gogs/gogs) is a painless, lightweight self-hosted Git service written in Go: repositories, issues, pull requests, wiki and webhooks.

This template runs the official `gogs/gogs:0.14` image with a persistent volume at `/data` that holds repositories, configuration and the database. On first visit you see the install page: choose SQLite3 as the database type, set Domain and Application URL to this service's public Railway URL (https://...), set HTTP Port to 3000, optionally create the admin account under Admin Account Settings, then click Install. The first user to register becomes the admin. Git over HTTPS works through the public URL; SSH is not exposed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gogs | `gogs/gogs:0.14` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/gogs)
