# Deploy Kunbord on Railway

Open-source, self-hosted Kanban app with real-time collaboration.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kunbord)

## About

[Kunbord-open on Github](https://github.com/Haglund-software/Kunbord-open)

Kunbord is an open-source, self-hosted Kanban app with real-time collaboration. Organise work in multiple workspaces and boards, invite your team, and keep your content encrypted before it reaches the database.

This template deploys the Kunbord frontend, backend, a Caddy reverse proxy and a PostgreSQL database. The backend creates and updates the database tables when it starts, and the encryption keys are generated for you.

Kunbord needs PostgreSQL 17 or later. Use the included Railway database over private networking, or point `DATABASE_URL` at an external one such as Neon.

Only the Caddy service should have a public domain. Keep the backend and frontend private, and run a single backend replica.

The first account you create becomes the owner, so sign up as soon as the deployment is ready.

Email is optional. Without it, accounts work unconfirmed and nobody can reset a forgotten password. If you turn it on later, existing users must confirm their address before they can sign in again. Set either Resend or SMTP, not both, or the backend won't start.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Backend | [Haglund-software/Kunbord-open](https://github.com/Haglund-software/Kunbord-open) (root: /backend/Dockerfile) | Worker |
| Caddy | [Haglund-software/Kunbord-open](https://github.com/Haglund-software/Kunbord-open) (branch: main) (root: caddy/dockerfile) | Web service |
| Frontend | [Haglund-software/Kunbord-open](https://github.com/Haglund-software/Kunbord-open) (root: /frontend/dockerfile) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Backend | 4475 | Port the backend listens on. |
| `PUBLIC_URL` | Backend | - | The address people open Kunbord on, used in email links. Change it if you add your own domain. |
| `DATABASE_URL` | Backend | - | Connection to the Postgres service, encrypted with SSL. Keep as is. |
| `ALLOWED_ORIGINS` | Backend | - | Browser addresses allowed to call the backend. Change it together with PUBLIC_URL. |
| `ASPNETCORE_URLS` | Backend | http://[::]:4475 | Listens on both IPv4 and IPv6. Keep as is. |
| `MIGRATE_ON_START` | Backend | true | Creates and updates the database tables when the backend starts. Keep true, and run only one replica. |
| `ENCRYPTION_MASTER_KEY_1` | Backend | - | Generated when the project is created. Encrypts your data. Keep a copy outside Railway and never change it. |
| `ENCRYPTION_BLIND_INDEX_KEY` | Backend | - | Generated when the project is created. Keeps usernames unique. Keep a copy outside Railway and never change it. |
| `PORT` | Caddy | 80 | Port Caddy listens on. The public domain must point to this port. |
| `TRUSTED_PROXIES` | Caddy | 0.0.0.0/0 ::/0 | Accepts that header from any connection, as Railway publishes no proxy IP range. Keep as is, and never add a TCP proxy to this service. |
| `BACKEND_UPSTREAM` | Caddy | - | Private address of the backend service. Keep as is. |
| `CLIENT_IP_HEADER` | Caddy | X-Real-IP | Header where Railway puts the visitor's IP address, used for rate limits. Keep as is. |
| `FRONTEND_UPSTREAM` | Caddy | - | Private address of the frontend service. Keep as is. |
| `TRUSTED_PROXIES_STRICT` | Caddy | off | Needed with TRUSTED_PROXIES, or all visitors share one rate limit. Keep as is. |
| `PORT` | Frontend | 3000 | Frontend container port |
| `VITE_SITE_ORIGIN` | Frontend | - | Sets the public URL from the Caddy proxy. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** C#, TypeScript, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/kunbord)
