# Deploy crowdsec-threat-hub on Railway

Self-hosted CrowdSec hub: central LAPI, community blocklists, dashboard

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/crowdsec-threat-hub)

## About

Deploying takes one click and provisions the three services (crowdsec,
postgres, dashboard), the two persistent volumes, both public domains and
every variable. Nothing to type: secrets are generated per deploy
(POSTGRES_PASSWORD, BOUNCER_KEY_EDGE) and cross-service references wire the
database in automatically. First boot takes about a minute: the crowdsec
service waits for Postgres, rewrites its db_config to pgx, syncs the hub,
registers the EDGE bouncer and starts the Local API; the dashboard runs
Metabase migrations on first start.

Hosting a central CrowdSec hub means you own your threat-intelligence store:
decisions, alerts and bouncer registrations live in your Postgres, not in a
vendor SaaS. The engine subscribes to the free community blocklist (CAPI) so
known-bad IPs are blocked proactively, and your own signals can be added with
cscli decisions add or via the console. The Local API is a small Go service;
RAM footprint measured on the reference deployment is roughly 120 to 160 MB
for crowdsec (with community blocklists loaded), about 70 to 100 MB for
Postgres, and 1.0 to 1.3 GB for Metabase, whose JVM heap is capped at 700 MB
via JAVA_OPTS to keep the dashboard service predictable. The
LAPI healthcheck endpoint is /health (unauthenticated and DB-gated, with a
300 second window for the first-boot hub sync and migrations); the dashboard
is gated on the container being up plus its own restart policy instead,
because Metabase has no dotless unauthenticated route and Railway rejects
dots in healthcheck paths.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | [lNamelessl/crowdsec-railway-template](https://github.com/lNamelessl/crowdsec-railway-template) (root: postgres) | Database |
| crowdsec | [lNamelessl/crowdsec-railway-template](https://github.com/lNamelessl/crowdsec-railway-template) (root: crowdsec) | Web service |
| dashboard | [lNamelessl/crowdsec-railway-template](https://github.com/lNamelessl/crowdsec-railway-template) (root: dashboard) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `DB_PASSWORD` | crowdsec | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/crowdsec`

**Category:** Observability · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/crowdsec-threat-hub)
