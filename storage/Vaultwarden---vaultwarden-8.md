# Deploy Vaultwarden on Railway

Lightweight Bitwarden-compatible password manager server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vaultwarden-8)

## About

[Vaultwarden](https://github.com/dani-garcia/vaultwarden) is a lightweight, Bitwarden-compatible server for storing passwords, notes and secrets. It works with the official Bitwarden browser extensions, desktop and mobile apps.

This template runs the official `vaultwarden/server:latest` image with a persistent volume at `/data`, so your vault database and attachments survive redeploys. It uses the built-in SQLite database, so no separate database service is needed. The server's domain is set to your Railway public URL, and a random admin token is generated for you. On first visit, create your account with Create account. Open the service's Variables tab in Railway to read `ADMIN_TOKEN` and sign in at `/admin` with it. Once your own account exists, open the admin page and turn off Allow new signups so strangers cannot register on your server.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Vaultwarden | `vaultwarden/server:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_TOKEN` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/vaultwarden-8)
