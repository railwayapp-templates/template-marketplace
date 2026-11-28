# Deploy Web-Check | (Just Updated) Website OSINT Analyzer, DNS, SSL, Ports and Headers, Not Open to the Internet on Railway

Web-Check website analyzer: DNS, SSL, headers, port scan API behind a login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/web-check-or-just-updated-website-osint-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the login password is generated, the whole site and its API sit behind that login, and there is nothing to configure. Web-Check is a self-hosted website analyzer: give it a URL and it returns the DNS records, TLS certificate, HTTP headers, open ports, redirect chain, tech stack, cookies, security headers, carbon footprint and a screenshot, as a browser dashboard or as a JSON API. A free, self-hosted alternative to a pile of one-off OSINT and site-audit web tools.

This template runs one service, **web-check**: the upstream Web-Check 2.4.2 image, pinned by digest, through a thin wrapper. It keeps no state, so it needs no volume and no database. One public domain serves the dashboard at `/check` and the API at `/api`. The listener is on Railway's injected `PORT`, and the healthcheck is `GET /healthz`.

**What the wrapper fixes.** Upstream Web-Check has no login at all, and its `/api` endpoints fetch, port-scan and screenshot any address a visitor names, from your Railway project's IP address. A plain deploy is therefore an open scanner that anyone who finds the domain can aim at a third party in your name. The wrapper runs upstream's server on a loopback port and puts a login proxy on the public port: user `admin`, password from the `ADMIN_PASSWORD` variable, accepted as HTTP Basic or as `Authorization: Bearer`. Only `GET /healthz` is open. The container refuses to start if `ADMIN_PASSWORD` is empty.

**Using it.** Open the domain, sign in as `admin` with `ADMIN_PASSWORD`, and enter a URL. From code, call `GET /api/CHECK?url=SITE` with the Bearer header, for example `/api/dns`, `/api/ssl`, `/api/headers`, `/api/ports`, `/api/screenshot`. A check that needs a network path Railway does not provide may report an error for that one check; the others are unaffected.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `web-check` service)
- Private URL: `http://web-check.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `web-check` service is the password of the user `admin`
- Auth: send `Authorization: Bearer ADMIN_PASSWORD value` on every call (HTTP Basic `admin:ADMIN_PASSWORD value` also works). Without it every path except `GET /healthz` answers 401 with `{"error":"authentication required"}`, and so does a wrong key. Web-Check's own API is read-only (GET); a write request without a key answers `write without key: 401`. There is no sign-up.
- Health: `GET /healthz` returns 200 with `{"status":"ok","ready":true,"version":...}`

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web-check | `ghcr.io/bon5co/web-check-railway:2.4.2@sha256:133d6854532113b07b111bda0d67225c9e6377479eb2b8bcddeddb9a69cddd90` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/web-check-or-just-updated-website-osint-)
