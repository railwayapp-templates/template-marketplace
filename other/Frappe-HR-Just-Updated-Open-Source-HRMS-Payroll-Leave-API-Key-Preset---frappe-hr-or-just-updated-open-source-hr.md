# Deploy Frappe HR | (Just Updated) Open-Source HRMS, Payroll & Leave, API Key Preset on Railway

Frappe HR open-source HRMS: payroll, leave, attendance on ERPNext + API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/frappe-hr-or-just-updated-open-source-hr)

## About

Frappe HR (the HRMS app, built on ERPNext and the Frappe framework) is a complete open-source HR and payroll system: employee records, leave and holiday management, attendance and shift scheduling, expense claims, payroll with salary structures and slips, recruitment, appraisals and onboarding. Every document type is exposed over a REST API. It is the open-source alternative to BambooHR, Gusto-style payroll tools and per-seat HRIS subscriptions.

This template deploys Frappe HR (frappe 15, erpnext 15, hrms 15) as **two** services, the application and MariaDB, off images pinned to an exact version. There is **no build step**: both images are prebuilt, so the deploy is a pull. The deploy form has nothing you have to fill in, and the `Administrator` account already has an API key and secret.

Frappe HR is not one process. A working install needs the web server, a background worker for every queued job (emails, payroll runs, scheduled reports), a scheduler for cron-driven documents, a socket.io service for realtime updates, redis for the cache and the job queues, and nginx in front to serve the built assets and route the websocket. `frappe_docker` splits those across six containers around a **shared `sites/` volume**.

A Railway volume attaches to exactly one service, and frappe's web, worker and scheduler all read and write the same `sites/` directory. So on Railway, Frappe HR is a single container by necessity: this template runs the full process set under `honcho`, exactly as `bench start` does, and if any one process exits the container is restarted rather than left half-running. Redis runs inside that container, which is why you pay for two services and not four.

What this template does differently from a stock ERPNext deploy with the HR app added by hand:

- **HRMS is installed at first boot.** The site is created with `erpnext` and `hrms` together, so the Leave Type, Salary Structure, Payroll Entry and Attendance doctypes exist from the first login. Nothing to install from the app store.
- **The API key pair is preset.** `Administrator` gets `FRAPPE_API_KEY` and `FRAPPE_API_SECRET` from the service variables on every boot, so a script or an AI agent can call the REST API with a token header and never opens the login page.
- **Custom domains work without re-creating the site.** The site directory is named `hr` and nginx passes that fixed name as `X-Frappe-Site-Name`, so frappe resolves the same site whatever `Host` it arrives with.

Sizing: expect roughly 500-600 MB for the application container at idle and 250-350 MB for MariaDB, so the Hobby plan is enough to start. `GUNICORN_WORKERS` and `FRAPPE_WORKER_QUEUES` are ordinary Railway variables.

**First boot takes about 5 minutes.** The entrypoint runs `bench new-site --install-app erpnext --install-app hrms`, which creates the database and builds the doctypes of three apps before anything listens on a port. The template sets no healthcheck, because Railway's 300 second default would race it. Every later boot finds the existing site and starts in seconds.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the `frappe-hr` service's generated domain)
- Private URL: `http://frappe-hr.railway.internal:8080`
- Credentials: API key in the variable `FRAPPE_API_KEY`, API secret in `FRAPPE_API_SECRET`; browser login is `Administrator` with the password in `ADMIN_PASSWORD`
- Auth: send the header `Authorization: token FRAPPE_API_KEY:FRAPPE_API_SECRET` on every API call; a request without it answers 403, a wrong key answers 401
- Health: `GET /api/method/ping` returns 200 `{"message":"pong"}` without authentication

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| frappe-hr | `ghcr.io/bon5co/frappe-hr-railway:latest` | Web service |
| mariadb | `ghcr.io/bon5co/erpnext-railway-mariadb:latest` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `ADMIN_PASSWORD` | frappe-hr | (secret) |
| `FRAPPE_API_KEY` | frappe-hr | (secret) |
| `DB_ROOT_PASSWORD` | frappe-hr | (secret) |
| `FRAPPE_API_SECRET` | frappe-hr | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/frappe/frappe-bench/sites`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/frappe-hr-or-just-updated-open-source-hr)
