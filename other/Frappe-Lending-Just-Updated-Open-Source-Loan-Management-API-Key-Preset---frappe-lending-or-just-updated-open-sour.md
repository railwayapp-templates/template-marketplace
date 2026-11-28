# Deploy Frappe Lending | (Just Updated) Open-Source Loan Management, API Key Preset on Railway

Frappe Lending open-source loan management: loans, schedules, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/frappe-lending-or-just-updated-open-sour)

## About

Frappe Lending is an open-source loan management system built on ERPNext and the Frappe framework: loan products, loan applications, disbursements, repayment schedules, interest accrual, demands and dunning, loan security and pledges, restructuring and write-offs. Every document type is exposed over a REST API. It is a self-hosted alternative to commercial loan management software and loan origination systems.

This template deploys Frappe Lending (frappe 16, erpnext 16.60.0, lending 16.8.2) as **two** services, the application and MariaDB. The deploy form has nothing you have to fill in, and the `Administrator` account already has an API key and secret.

Frappe Lending is not one process. A working install needs the web server, a background worker for queued jobs (interest accrual, demand generation, emails), a scheduler, a socket.io service for realtime updates, redis for the cache and the job queues, and nginx in front to serve the built frontend. `frappe_docker` splits those across six containers around a shared `sites/` volume.

A Railway volume attaches to exactly one service, and frappe's web, worker and scheduler all read and write the same `sites/` directory. So on Railway, Frappe Lending is a single container by necessity: this template runs the full process set under `honcho`, exactly as `bench start` does, and if any one process exits the container is restarted rather than left half-running. Redis runs inside that container, which is why you pay for two services and not four.

What this template does differently from a stock Frappe Lending deploy:

- **The app is in the image.** Upstream publishes no image that carries the Lending app; the usual route is `pip install` against a mounted volume on every boot. This template's image installs `lending` v16.8.2 from its release tag on top of a digest-pinned `frappe/erpnext:v16.60.0` and builds the frontend assets at image build time.
- **The API key pair is preset.** `Administrator` gets `FRAPPE_API_KEY` and `FRAPPE_API_SECRET` from the service variables on every boot, so a script or an AI agent can call the REST API with a token header and never opens the login page.
- **Public sign-up is closed.** Nobody can register an account from the internet; you create users from the admin desk.
- **Custom domains work.** nginx passes the fixed site name `loans` as `X-Frappe-Site-Name`, so frappe resolves the same site whatever `Host` arrives.

**First boot creates the site before anything listens on a port**: `bench new-site --install-app erpnext --install-app lending` takes several minutes because ERPNext installs first. The template sets no healthcheck, because Railway's 300 second default would race a slow first boot. Every later boot finds the existing site and starts in seconds.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the `frappe-lending` service's generated domain); the desk is at `/app`
- Private URL: `http://frappe-lending.railway.internal:8080`
- Credentials: API key in the variable `FRAPPE_API_KEY`, API secret in `FRAPPE_API_SECRET`; browser login is `Administrator` with the secret in `ADMIN_PASSWORD`
- Auth: send the header `Authorization: token FRAPPE_API_KEY:FRAPPE_API_SECRET` on every API call; a request without it answers 403, a wrong key answers 401
- Health: `GET /api/method/ping` returns 200 `{"message":"pong"}` without authentication

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| frappe-lending | `ghcr.io/bon5co/frappe-lending-railway:latest` | Web service |
| mariadb | `ghcr.io/bon5co/erpnext-railway-mariadb:latest` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `ADMIN_PASSWORD` | frappe-lending | (secret) |
| `FRAPPE_API_KEY` | frappe-lending | (secret) |
| `DB_ROOT_PASSWORD` | frappe-lending | (secret) |
| `FRAPPE_API_SECRET` | frappe-lending | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/frappe/frappe-bench/sites`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/frappe-lending-or-just-updated-open-sour)
