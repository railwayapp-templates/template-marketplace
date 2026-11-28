# Deploy LubeLogger | (Just Updated) Self-Hosted Vehicle Maintenance & Fuel Tracker, Login Locked From Boot on Railway

LubeLogger self-hosted vehicle maintenance and fuel tracker, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lubelogger-or-just-updated-self-hosted-v)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password is generated, sign-in is switched on before the first request, and the REST API takes the same credentials. LubeLogger is a self-hosted vehicle maintenance and fuel mileage tracker: service records, repairs, fuel fills, taxes, reminders and reports for every vehicle you own.

This template runs one service, **lubelogger** (.NET with a built-in SQLite database), with the database, uploaded documents and the cookie keys on one volume mounted at `/App/data`. There is no separate database service to run.

**Sign-in is on from the first request.** Upstream starts with authentication off, so a stock deploy hands your garage records, odometer history and uploaded documents to anyone who finds the URL. This template's image turns authentication on, derives the root user's hashed credentials from `ADMIN_PASSWORD` at boot and refuses to start if the password is empty. The username is `admin`; add an `ADMIN_USERNAME` variable to change it.

**What persists.** Vehicles, records, reminders and uploaded files live on the volume at `/App/data`. The ASP.NET cookie-encryption keys live there too, so browser sign-ins also survive a redeploy instead of being logged out each time.

**Using the web interface.** Open the public URL and sign in as `admin` with the `ADMIN_PASSWORD` value from the service variables.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `lubelogger` service)
- Private URL: `http://lubelogger.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `lubelogger` service; the username is `admin` (add an `ADMIN_USERNAME` variable to change it)
- Auth: HTTP Basic with `admin` and the `ADMIN_PASSWORD` value on every `/api` request; without valid credentials every `/api` endpoint answers `401`
- Health: `GET /health` returns 200 without credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| lubelogger | `ghcr.io/bon5co/lubelogger-railway:1.7.4@sha256:bcbb235d3969cda7a1b94201b13cef36ec3726309667cbed1b03cb758afd7ee0` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/App/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/lubelogger-or-just-updated-self-hosted-v)
