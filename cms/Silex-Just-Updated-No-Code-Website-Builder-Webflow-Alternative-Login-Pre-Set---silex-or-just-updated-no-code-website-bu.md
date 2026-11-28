# Deploy Silex | (Just Updated) No-Code Website Builder, Webflow Alternative, Login Pre-Set on Railway

Silex no-code website builder: self-hosted editor, login and API ready

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/silex-or-just-updated-no-code-website-bu)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no field to fill: `SILEX_ADMIN_PASSWORD` and `SILEX_SESSION_SECRET` are generated for you. Silex, the open-source no-code website builder, comes up behind a login that already exists (upstream Silex has none), with a volume that keeps every site, asset and published page across redeploys, and a public HTTPS address. The contract below lists every address, variable name and one script that checks health, proves a write is refused without the password, then creates and lists a website over the API.

Silex here is the official `silexlabs/silex` image, version 3.7.0, pinned by digest, wrapped with Caddy HTTP basic auth. Silex is a visual website editor (a Webflow and Wix alternative) that exports clean static HTML and CSS, with a REST API for websites, assets and publication. Sites are stored as files, not in a database.

Upstream Silex ships a file-system storage connector with no authentication at all: anyone who can reach the URL can open the editor and edit or delete every site. A bare deploy of the stock image on a public Railway domain would be exactly that. This template runs Caddy on Railway's injected `PORT` and keeps Silex on loopback behind it. Every route needs HTTP basic auth (user `admin`, password `SILEX_ADMIN_PASSWORD`) except `/healthz`, which Silex itself answers, so the healthcheck fails when Silex is down rather than when the proxy is.

Everything Silex writes lives on the volume mounted at `/data`: the website sources under `/data/storage` and the published output under `/data/hosting`. Redeploys keep them, and the credentials stay the same because the variables are generated once per deploy of the template, not per boot. The Caddy password hash is derived from `SILEX_ADMIN_PASSWORD` at every start.

Change the password by editing `SILEX_ADMIN_PASSWORD` in the service variables and redeploying.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the `silex` service's generated domain)
- Private URL: `http://silex.railway.internal:8080`
- Credentials: username `admin`, password in the variable `SILEX_ADMIN_PASSWORD`
- Auth: HTTP Basic (`curl -u admin:$SILEX_ADMIN_PASSWORD`) on every route except `/healthz`; the API is `/api/website?connectorId=fs-storage` (`GET` lists websites, `PUT` with `{"name": "..."}` creates one); the editor is at `/`
- Health: `GET /healthz` returns 200 without authentication

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| silex | `ghcr.io/bon5co/silex-railway:3.7.0@sha256:fcadfd43983a30ae65b61039abcf5ec3ef1c33b35363327540c501692feda00b` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SILEX_ADMIN_PASSWORD` | (secret) |
| `SILEX_SESSION_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/silex-or-just-updated-no-code-website-bu)
