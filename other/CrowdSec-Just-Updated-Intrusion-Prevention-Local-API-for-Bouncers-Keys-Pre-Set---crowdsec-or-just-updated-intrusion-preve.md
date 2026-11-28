# Deploy CrowdSec | (Just Updated) Intrusion Prevention Local API for Bouncers, Keys Pre-Set on Railway

CrowdSec Local API server for bouncers, API keys and agent login preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/crowdsec-or-just-updated-intrusion-preve)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. CrowdSec, the open-source intrusion-prevention engine, comes up as a Local API (LAPI) decision server with a bouncer API key and a machine login already registered from generated secrets, a volume that keeps its database and configuration across redeploys, and a public HTTPS address. The contract below lists every address, variable name and one script that pushes a ban decision and reads it back the way a bouncer would.

CrowdSec here is the official `crowdsecurity/crowdsec` image, version 1.8.2. Agents report alerts and ban decisions to the LAPI; bouncers (firewall, nginx, Traefik, Caddy, Cloudflare, your own code) query it for the list of addresses to block.

This template runs one service from a wrapper image pinned by digest. The wrapper makes the LAPI listen on Railway's port, registers the machine login `railway-agent` (password `AGENT_PASSWORD`) and one bouncer per `BOUNCER_KEY_NAME` variable on every boot, and keeps the database, hub data and the whole `/etc/crowdsec` directory on the single volume mounted at `/var/lib/crowdsec/data`. To add a bouncer, add a variable `BOUNCER_KEY_NAME` with a random value and redeploy; the bouncer `NAME` then authenticates with that key.

This is the decision server only. The local log-parsing agent and the online API are switched off, so the community blocklist is not pulled and this service parses no logs by itself: remote CrowdSec agents (running next to the services you protect) push alerts to it, and bouncers read decisions from it. Anonymous machine registration on `/v1/watchers` is a CrowdSec upstream behaviour: unvalidated machines can register but cannot read decisions, so the only effect of abuse is rows in the database.

### Agent contract

- Public URL: `CROWDSEC_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`)
- Private URL: `http://crowdsec.railway.internal:8080`
- Credentials: `BOUNCER_KEY_DEFAULT` (bouncer API key, generated, 32 characters); `AGENT_PASSWORD` (password of the machine `railway-agent`, generated, 32 characters)
- Auth: bouncers send `X-Api-Key: $BOUNCER_KEY_DEFAULT` on `GET /v1/decisions`; agents log in with `POST /v1/watchers/login` (`machine_id` `railway-agent`, `password`) and send the returned token as `Authorization: Bearer TOKEN` on `POST /v1/alerts`
- Health: `GET /health` returns 200 without authentication; `GET /v1/decisions` without a key returns 403 and `POST /v1/alerts` without a token returns 401 (write without key: 401)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| crowdsec | `ghcr.io/bon5co/crowdsec-railway:latest@sha256:f3840b814029b5c892fbc1b33cc26f34cd4596ff1cfb95f94fb89fdd56bb0654` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `AGENT_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/crowdsec/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/crowdsec-or-just-updated-intrusion-preve)
