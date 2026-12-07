# Deploy Checkmate on Railway

Self-hosted uptime and infrastructure monitoring with status pages

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/checkmate-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/checkmate-2?utm_campaign=checkmate)

![Checkmate dashboard](https://raw.githubusercontent.com/INAPP-Mobile/checkmate/main/assets/checkmate-dashboard.webp)

Checkmate is an open-source uptime and infrastructure monitoring app — track websites, servers, and Docker hosts in real time, get alerted on incidents, and publish status pages. This template ships Checkmate 4.2.1 pinned by digest with a MongoDB 8.0 companion, so the deploy form has one field: the JWT secret.

One click deploys Checkmate with a MongoDB 8.0 companion. The first boot wires the database, derives the public URL from the live domain, and lands on the Checkmate login page — register the first account in the UI and start adding monitors. No email verification step; the first account becomes the instance superadmin.

What gets deployed:

- **checkmate** — Checkmate 4.2.1 (Node 24), all-in-one app serving the API and web client on one port
- **mongo** — MongoDB 8.0 companion with a persistent volume at `/data/db`
- **First account** — register in the UI (local auth, no email verification); the first account is the instance superadmin

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| checkmate | [INAPP-Mobile/checkmate](https://github.com/INAPP-Mobile/checkmate) | Web service |
| mongo | [INAPP-Mobile/checkmate](https://github.com/INAPP-Mobile/checkmate) (root: mongo) | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JWT_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/db`

**Category:** Observability · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/checkmate-2)
