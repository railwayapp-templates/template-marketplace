# Deploy DumbAssets | (Just Updated) Self-Hosted Asset Tracker, Warranty and Maintenance API, PIN Locked on Railway

DumbAssets self-hosted asset tracker, warranties, REST API, PIN login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dumbassets-or-just-updated-self-hosted-a)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: a 10 digit PIN is generated, the asset register is locked behind it from the first request, and the REST API takes that PIN as a cookie. DumbAssets is a self-hosted asset tracker: assets and sub-components, warranties, maintenance events, photos, receipts, manuals, tags and notifications, kept as plain files.

This template runs one service, **dumbassets** (a single Node process serving the web app and the REST API), with every record and uploaded file on one volume mounted at `/app/data`. There is no separate database service to run.

**Locked from boot.** A stock DumbAssets serves the whole register to anyone with the URL when its PIN variable is unset or empty, prints the PIN in clear text to the deploy log on every start, counts failed PIN attempts per socket address (behind Railway's edge that address rotates per request, so the lockout never reliably fires), and builds its links from `localhost`. This template's image refuses to start without a valid PIN, keeps the PIN out of the log, counts attempts per real client address and sets `BASE_URL` from the Railway domain.

**What persists.** Assets, components, warranties, maintenance events, images, receipts and manuals live on the volume at `/app/data`.

**Using the web interface.** Open the public URL and enter the `DUMBASSETS_PIN` value from the service variables.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `dumbassets` service)
- Private URL: `http://dumbassets.railway.internal:8080`
- Credentials: the variable `DUMBASSETS_PIN` on the `dumbassets` service (10 digits)
- Auth: send the header `Cookie: DUMBASSETS_PIN=DUMBASSETS_PIN_VALUE` (the value of the `DUMBASSETS_PIN` variable) on every `/api` request; without it the API answers `401`
- Health: `GET /login` returns 200 without credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dumbassets | `ghcr.io/bon5co/dumbassets-railway:1.0.11@sha256:01679bec73d590bd5d3f5a17097f3ee106a01252d42e2d76c6a27a078fab4cb7` | Web service |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/dumbassets-or-just-updated-self-hosted-a)
