# Deploy grocy-railway on Railway

Self-hosted household ERP: stock, shopping list, chores — zero prompts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grocy-railway)

## About

This template deploys **Grocy 4.7.1** — the self-hosted household ERP (grocery stock, shopping list, recipes, chores, batteries, tasks) — as a single container on Railway with one persistent volume and zero required deploy-form prompts.

**First login is `admin` / `admin`. Change the password immediately** (top-right user menu, then Users, then admin, then edit) — your instance is on the public internet, so this is not optional.

After deploying, open your Railway domain, sign in with those default credentials, and Grocy walks you through first use: add products, track stock, plan meals.

One-click deploy button:

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grocy-railway)

Grocy is a PHP + SQLite application that runs entirely in one container — no external database service, no sidecars. This template serves the official, digest-pinned LinuxServer.io image of Grocy 4.7.1 (unchanged upstream), fronts it with Railway's TLS edge pointed at the container's fixed nginx port 80, and keeps every byte of state in the `/config` volume.

Hosting Grocy yourself means your household's data — stock levels, shopping lists, recipes, chore schedules — lives in a single SQLite file on **your** volume. Nothing leaves your instance; there is no cloud account, no telemetry, no vendor lock-in. The template provisions:

- **One service** — the digest-pinned `linuxserver/grocy` image (Grocy 4.7.1), unmodified upstream (Railway terminates TLS at the edge and forwards to the container's port 80).
- **One volume** mounted at `/config` — the SQLite database, `config.php`, plugins, and caches all live there, so everything persists across deploys and restarts.
- **Zero required variables** — Grocy works out of the box; optional `GROCY_*` overrides can be added later in the Variables tab.

Rough sizing: Grocy idles under ~100 MB of RAM; a household database with thousands of stock entries is a few MB. The default volume size is far more than a household ever needs. First boot runs Grocy's database migration automatically when you first open the site.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| grocy | [lNamelessl/grocy-railway](https://github.com/lNamelessl/grocy-railway) | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/grocy-railway)
