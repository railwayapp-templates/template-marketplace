# Deploy Beszel | (Just Updated) Self-Hosted Server Monitoring Hub, Uptime Kuma and Grafana Alternative, Admin Login Generated on Railway

Beszel self-hosted server monitoring hub, Docker stats, admin generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/beszel-or-just-updated-self-hosted-serve)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator account is created at first boot with a generated password, nobody can claim the instance first, and the database and the hub's SSH key live on a volume. Beszel is a lightweight self-hosted server monitoring hub with history, Docker container stats and alerts, a simple alternative to Grafana with Prometheus, Netdata and Uptime Kuma for watching your own servers.

This template runs one service, **beszel**: the upstream Beszel hub v0.21.2 image, pinned by digest, through a thin wrapper, with a volume at `/beszel_data` that holds the PocketBase database and the hub's SSH key. One public domain serves the dashboard and the REST API. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /api/health`.

**What the wrapper fixes.** Upstream Beszel shows a first-run page and, while no user exists, accepts an anonymous `POST /api/beszel/create-user` that makes the caller the administrator, so on a public domain the first visitor owns the instance and every server it monitors. It also listens on a fixed port 8090 and ignores Railway's `PORT`, and the upstream image has no shell, so nothing can adapt it at start. The wrapper adds a static shell, refuses to start if `USER_PASSWORD` is empty or shorter than 8 characters, and lets upstream seed the administrator from it on the first boot, before the server accepts a request, so the first-user route is gone from then on. Measured on an unmodified `henrygd/beszel:0.21.2` run locally: `GET /api/beszel/first-run` answered `firstRun` true, an anonymous create-user call answered 200, and that stranger's account then signed in. On the wrapper the same calls answer `firstRun` false and 404, and the users collection refuses an anonymous create with 403. Not reproduced on a Railway control of the incumbent listing.

**Using it.** Open the domain and sign in as `admin@example.com` with `USER_PASSWORD`. Add monitored servers in the dashboard: it shows the agent command, the hub's public key and a universal token for each host. Everything the dashboard does is also the REST API: sign in at `POST /api/collections/users/auth-with-password` with `identity` and `password`, then send the returned token in an `Authorization: Bearer` header. `USER_PASSWORD` is read at the first boot only; change the password in the dashboard afterwards, and redeploys keep the same account. To use another administrator address add a `USER_EMAIL` variable before the first boot. For a custom domain add an `APP_URL` variable.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `beszel` service)
- Private URL: `http://beszel.railway.internal:8080`
- Credentials: the variable `USER_PASSWORD` on the `beszel` service is the password of the administrator `admin@example.com` (the address is fixed unless you add a `USER_EMAIL` variable)
- Auth: `POST /api/collections/users/auth-with-password` with a JSON body of `identity` and `password` returns `token`; send it as `Authorization: Bearer` on every call. Without it a write answers 401. Public sign-up is closed.
- Health: `GET /api/health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| beszel | `ghcr.io/bon5co/beszel-railway:0.21.2@sha256:0365af0478895e1df524a5abb8ee478f294c0c13d90e9d63f6ff68191ac21694` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `USER_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/beszel_data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/beszel-or-just-updated-self-hosted-serve)
