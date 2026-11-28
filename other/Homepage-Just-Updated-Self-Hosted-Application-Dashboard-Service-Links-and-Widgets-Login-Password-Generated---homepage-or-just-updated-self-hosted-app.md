# Deploy Homepage | (Just Updated) Self-Hosted Application Dashboard, Service Links and Widgets, Login Password Generated on Railway

Homepage self-hosted app dashboard, service links and widgets, with a login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/homepage-or-just-updated-self-hosted-app)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the login password is generated, the whole dashboard sits behind that login, and the YAML config lives on a volume. Homepage is a self-hosted application dashboard: service links, status checks, bookmarks and widgets for 100+ services on one fast start page, a free alternative to Heimdall, Dashy and Homarr.

This template runs one service, **homepage**: the upstream Homepage v2.8.0 image, pinned by digest, through a thin wrapper, with a volume at `/app/config` that holds `services.yaml`, `settings.yaml`, `bookmarks.yaml` and `widgets.yaml`. One public domain serves the dashboard. The login proxy listens on Railway's injected `PORT`, and the healthcheck is `GET /healthz`.

**What the wrapper fixes.** A stock Homepage container answers every request, health probes included, with `400 Host validation failed` until `HOMEPAGE_ALLOWED_HOSTS` names the domain, so a plain Railway deploy never goes healthy; and it has no login of its own, so once the host is allowed anyone with the URL reads the dashboard. The wrapper builds the allowed-hosts list from Railway's own variables (public domain, private domain, the healthcheck host), runs Homepage on a loopback port, and puts a login proxy in front: user `admin`, password from the `ADMIN_PASSWORD` variable. It refuses to start if `ADMIN_PASSWORD` is empty. Measured on Homepage v2.8.0 in a container with the variable unset: 400 on every path including `/api/healthcheck`. Not reproduced on a Railway control of the incumbent listing.

**Using it.** Open the domain, your browser asks for a login, and you sign in as `admin` with `ADMIN_PASSWORD`. Upstream's sample config is seeded on first start. To change the dashboard, edit the YAML files on the volume, or set `SERVICES_YAML`, `SETTINGS_YAML`, `BOOKMARKS_YAML` or `WIDGETS_YAML` to a complete file: a set variable replaces its file at every boot. For a custom domain, add it to a `HOMEPAGE_ALLOWED_HOSTS` variable; it is appended to the generated list. Secrets used in widgets go in `HOMEPAGE_VAR_*` variables.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `homepage` service)
- Private URL: `http://homepage.railway.internal:8080` (send the `Authorization` header there too)
- Credentials: the variable `ADMIN_PASSWORD` on the `homepage` service is the password of the user `admin`
- Auth: HTTP Basic (`admin` and the password) or `Authorization: Bearer ADMIN_PASSWORD` (the variable value) on every request except the health route; without it every path answers 401 with a `WWW-Authenticate` header. Homepage has no sign-up.
- Health: `GET /healthz` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| homepage | `ghcr.io/bon5co/homepage-railway:2.8.0@sha256:d18927839f3399486ad8a580967ff314849d063edaeb39ff4693c6fcc0d9099a` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/homepage-or-just-updated-self-hosted-app)
