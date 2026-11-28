# Deploy TREK (Persistent Data) on Railway

Collaborative trip planner: maps, itineraries, budgets, packing lists, MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/trek-persistent-data)

## About

TREK is a self-hosted, collaborative travel planner. Plan trips day by day on an interactive map, keep bookings, budgets, packing lists and documents in one place, and edit together with friends in real time. A built-in MCP server lets your own AI assistant read and update your trips.

TREK runs as one Node.js service with a SQLite database. This template deploys the official, unmodified `mauriceboe/trek` image pinned to v5.2.1, with one Railway volume that holds both the database and every uploaded file (covers, photos, documents, avatars). Your trips survive redeploys, restarts and upgrades.

You fill in one field at deploy time: the e-mail address for your admin account. The admin password and the encryption key are generated for your deployment.

This is a community template. It is not made or endorsed by the TREK project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| TREK | `mauriceboe/trek:5.2.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Timezone for logs, reminders and scheduled tasks, for example Europe/Berlin. |
| `PORT` | 3000 | Port TREK listens on. Pins Railway's injected PORT so the healthcheck and domain match. |
| `APP_URL` | - | Public address of TREK, used in e-mail links and for SSO redirects. Change it if you add a custom domain. |
| `NODE_ENV` | production | Run TREK in production mode. |
| `ADMIN_EMAIL` | - | E-mail address for the first admin account. You sign in with it. |
| `TRUST_PROXY` | 1 | Trust Railway's edge proxy for client IPs and HTTPS detection. |
| `ADMIN_PASSWORD` | (secret) | Password for the first admin account, generated for you. Copy it from here to sign in, then change it in Settings. |
| `ENCRYPTION_KEY` | - | Encrypts stored API keys and SSO secrets. Back it up; do not change it after first boot. |
| `ALLOWED_ORIGINS` | - | Origins allowed for CORS. Add your custom domain here, comma-separated. |

## Configuration

- **Start command:** `/bin/sh -c "mkdir -p /trek/data /trek/uploads && for d in data uploads; do cp -an /app/$d/. /trek/$d/ && rm -rf /app/$d && ln -s /trek/$d /app/$d; done && chown -R node:node /trek && exec dumb-init -- /usr/local/bin/trek-entrypoint"`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/trek`

**Category:** Other

[View on Railway →](https://railway.com/deploy/trek-persistent-data)
