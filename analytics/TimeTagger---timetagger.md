# Deploy TimeTagger on Railway

Self-hosted time tracking with an interactive timeline

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/timetagger)

## About

TimeTagger is a self-hosted time tracker with an interactive timeline: tag your time as you go, see where the day went at a glance, and export CSV or PDF reports to bill clients. One-click deploy creates a single TimeTagger service with a persistent volume and no companion database: each user's records live in files on the volume. After deploy, sign in as `admin` with the generated password from your project's variables, press Record, tag the entry, and the timeline and overview update immediately. There is no setup wizard and no email step.

Hosting TimeTagger on Railway keeps your time records on your own volume instead of a subscription SaaS. The deployment is a single always-on Python service: the wrapper maps Railway's injected `PORT` onto TimeTagger's bind address on every boot, serves the app at the root path, and bcrypt-hashes the generated deploy password into the `admin` login on every boot. The only deploy-form field is the generated admin password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| timetagger | [INAPP-Mobile/timetagger](https://github.com/INAPP-Mobile/timetagger) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/timetagger)
