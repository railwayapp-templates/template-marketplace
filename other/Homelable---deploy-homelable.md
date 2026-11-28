# Deploy Homelable on Railway

Self-hosted homelab diagram, inventory and documentation canvas

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-homelable)

## About

Homelable is an MIT-licensed, self-hosted canvas for drawing and documenting a homelab: hosts, VMs, containers, links, racks and docs.

Homelable is an MIT-licensed homelab diagram, inventory and documentation canvas.

The template builds both services, connects the frontend to the backend over Railway's private network, and generates the admin password and session secret.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| backend | `ghcr.io/onepush-dev/homelable-backend:3.7.1` | Database |
| frontend | `ghcr.io/onepush-dev/homelable-frontend:3.7.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SECRET_KEY` | (secret) | Secret that signs login session tokens (JWT), generated per deploy. Changing it signs everyone out. |
| `CORS_ORIGINS` | - | JSON list of browser origins the API accepts; defaults to the frontend's Railway domain. Add your custom domain here if you set one. |
| `HOMELABLE_ADMIN_PASSWORD` | (secret) | Password for the admin user, generated per deploy. Hashed with bcrypt at every boot; change it here and redeploy to rotate. |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Volume:** `/app/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-homelable)
