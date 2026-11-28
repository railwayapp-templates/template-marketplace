# Deploy Wanderer | (Just Updated) Self-Hosted Trail Database & GPS Route Planner, Ready to Use on Railway

Wanderer self-hosted trail database and GPS route planner, GPX upload API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wanderer-or-just-updated-self-hosted-tra)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the search key, the proxy secret and the encryption key are all generated, and Wanderer lets a client create its own account over the REST API, so nobody opens a registration page first. Wanderer is a self-hosted trail database and GPS route planner: upload GPX tracks, browse them on a map with elevation, plan routes, keep lists, and share trails.

This template runs three services from the stock upstream images, pinned by digest: **web** (the SvelteKit app and REST API, the only public service), **db** (the PocketBase API with the trail files and users on a volume at `/pb_data`) and **search** (Meilisearch, with its index on a volume at `/meili_data`). The private services listen on both IPv4 and IPv6, so they answer on Railway's private network.

**Sign-up is open by default.** Upstream allows anyone to register, which is what lets an agent create its own account with no human step. To close it after you have created your accounts, add a `PUBLIC_DISABLE_SIGNUP` variable set to `true` on the `web` service and redeploy.

**What persists.** Users, trails, GPX files, photos and lists live on the `db` volume; the search index is rebuilt from it if the `search` volume is lost. The keys are stable variables, so redeploys keep sessions and stored data valid.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `web` service)
- Private URL: `http://web.railway.internal:8080`
- Credentials: none are preset; the agent registers its own account (username, email and password are not template variables)
- Auth: `PUT /api/v1/user` creates the account, `POST /api/v1/auth/login` sets a `pb_auth` cookie to send on later requests; a write without that cookie answers `401`
- Health: `GET /` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| db | `flomp/wanderer-db:v0.21.2@sha256:2f8d7f29c2a473dce8e84b1a33ac3a692a21238c39b6757fa0e0162542d85865` | Database |
| web | `flomp/wanderer-web:v0.21.2@sha256:849f63732d3e751f077c1567bda77aebc68c8b5691271cb418e10efbcf2f364f` | Web service |
| search | `getmeili/meilisearch:v1.36.0@sha256:203a0854738be101bfdada825ac3cbf95e5681bc849757b6bc199e4cfae98faa` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POCKETBASE_PROXY_SECRET` | db | (secret) |
| `POCKETBASE_PROXY_SECRET` | web | (secret) |

## Configuration

- **Start command:** `/pocketbase serve --http=[::]:8090 --dir=/pb_data`
- **Volume:** `/pb_data`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/meilisearch --http-addr [::]:7700 --no-analytics`
- **Volume:** `/meili_data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/wanderer-or-just-updated-self-hosted-tra)
