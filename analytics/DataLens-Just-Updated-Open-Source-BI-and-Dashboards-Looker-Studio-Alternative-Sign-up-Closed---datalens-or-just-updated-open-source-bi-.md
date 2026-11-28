# Deploy DataLens | (Just Updated) Open-Source BI and Dashboards, Looker Studio Alternative, Sign-up Closed on Railway

DataLens open-source BI and dashboards, Looker Studio alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/datalens-or-just-updated-open-source-bi-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password, the master tokens, the database password and a fresh set of signing keys are generated, the admin account exists before the site is reachable, and public sign-up is closed. DataLens is open-source business intelligence from Yandex: dashboards, charts, datasets and connections to ClickHouse, PostgreSQL, MySQL and more, a self-hosted alternative to Looker Studio, Metabase and Tableau.

This template runs nine services from the DataLens 2.9.0 component images, each pinned by digest in a thin wrapper. **ui** owns the one public domain (port 8080, HTTP healthcheck at `/ping`) and serves the web app and the `/gateway` API. Behind it, all private: **ui-api** (the web back end), **us** (the united storage: workbooks, datasets, charts and dashboards), **auth** (accounts and sessions), **control-api** and **data-api** (dataset and chart queries), **meta-manager**, **temporal** (the background workflow engine), and **db**, PostgreSQL 16 with the seven DataLens databases and a volume at `/var/lib/postgresql`.

**What the wrapper fixes.** Upstream's compose file ships the same RSA signing keys, master tokens and crypto key in every install and leaves sign-up open. The db wrapper generates a fresh key set on first boot, keeps it on its volume, and serves it to the other services over Railway's private network behind a secret path; every service fetches its share before starting. Sign-up is off, and the `admin` account takes its password from the generated `AUTH_ADMIN_PASSWORD`. Redeploys keep the keys, the accounts and every workbook.

**Using it.** Open your domain and sign in as `admin` with `AUTH_ADMIN_PASSWORD` (a variable of the `auth` service). An agent signs in through the API, keeps the session cookie, and calls `/gateway/root/us/*` with it. First start migrates seven databases and takes several minutes; connect your own data sources from the Connections page.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `ui` service)
- Private URL: `http://ui.railway.internal:8080`
- Credentials: the variable `AUTH_ADMIN_PASSWORD` on the `auth` service (plain text, login `admin`); `US_MASTER_TOKEN` and `AUTH_MASTER_TOKEN` on the `db` service are internal service tokens, not for clients
- Auth: `POST /gateway/auth/auth/signin` with JSON `{"login":"admin","password":"AUTH_ADMIN_PASSWORD"}` answers 200 and sets the session cookies; send them back (`curl -b`) on every other call; calls without them answer 401
- Health: `GET /ping` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| temporal | `ghcr.io/bon5co/datalens-railway-temporal:2.9.0@sha256:7df84f1930122f236125a2cd03017f9df8601859fa18a7dc01afba9e27f11e16` | Worker |
| control-api | `ghcr.io/bon5co/datalens-railway-control-api:2.9.0@sha256:a725cdf2c7bae0d205a0d4629ace4143c0472b72a87413c102c1c39f7853a7a0` | Worker |
| auth | `ghcr.io/bon5co/datalens-railway-auth:2.9.0@sha256:c89e9037ea09d15674e8363b6f55ca144acd04bb25cbd8ec5373f65359052773` | Worker |
| ui-api | `ghcr.io/bon5co/datalens-railway-ui-api:2.9.0@sha256:3804f3c6a1a536f2815e84cfa0842409a8e8d217d2226dd2fb8eb044a83ae53b` | Worker |
| meta-manager | `ghcr.io/bon5co/datalens-railway-meta-manager:2.9.0@sha256:c58bbfae8a7b8a0e2c6375b5d853ff248c3a8b1b317d3b203d8e0822fb7bcb89` | Worker |
| db | `ghcr.io/bon5co/datalens-railway-db:2.9.0@sha256:066af1b62d686476b42b9b0f1e0e560bcaabec11040098d1a637fc80b2a997cb` | Database |
| us | `ghcr.io/bon5co/datalens-railway-us:2.9.0@sha256:9c0bf577e61171ad30c7a9537e17ffd169cf0eb1e38400e980de73966a8b406c` | Worker |
| data-api | `ghcr.io/bon5co/datalens-railway-data-api:2.9.0@sha256:de33b3f6016deac4b4ade0ffa41c63b88c92069e73c20c5f9846919c6dcf1c11` | Worker |
| ui | `ghcr.io/bon5co/datalens-railway-ui:2.9.0@sha256:fd7d8e5abd99b492c5e15ab556198dc46968761f2b613da444e6e67e3a668c5f` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `KEYS_TOKEN` | temporal | (secret) |
| `POSTGRES_PASSWORD` | temporal | (secret) |
| `KEYS_TOKEN` | control-api | (secret) |
| `US_MASTER_TOKEN` | control-api | (secret) |
| `KEYS_TOKEN` | auth | (secret) |
| `MASTER_TOKEN` | auth | (secret) |
| `US_MASTER_TOKEN` | auth | (secret) |
| `AUTH_ADMIN_PASSWORD` | auth | (secret) |
| `KEYS_TOKEN` | meta-manager | (secret) |
| `US_MASTER_TOKEN` | meta-manager | (secret) |
| `KEYS_TOKEN` | db | (secret) |
| `US_MASTER_TOKEN` | db | (secret) |
| `AUTH_MASTER_TOKEN` | db | (secret) |
| `POSTGRES_PASSWORD` | db | (secret) |
| `KEYS_TOKEN` | us | (secret) |
| `MASTER_TOKEN` | us | (secret) |
| `AUTH_MASTER_TOKEN` | us | (secret) |
| `KEYS_TOKEN` | data-api | (secret) |
| `US_MASTER_TOKEN` | data-api | (secret) |
| `KEYS_TOKEN` | ui | (secret) |
| `US_MASTER_TOKEN` | ui | (secret) |
| `AUTH_MASTER_TOKEN` | ui | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/datalens-or-just-updated-open-source-bi-)
