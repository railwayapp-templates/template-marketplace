# Deploy openknight on Railway

Lightweight self-hosted online chess: friends, matchmaking, Stockfish, Elo.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openknight)

## About

OpenKnight is a lightweight, self-hosted online chess platform: play friends with invite links, get matched with real opponents, or play Stockfish in your browser. Ratings, profiles and a leaderboard included.

This template deploys the OpenKnight app and a PostgreSQL database with a persistent volume, connected over Railway's private network. Secrets are generated automatically and database migrations run on startup. Run a single replica.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openknight | [synapsbranch-ux/openknight](https://github.com/synapsbranch-ux/openknight) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `APP_NAME` | openknight | OpenKnight |
| `NODE_ENV` | openknight | production |
| `ALLOW_REGISTRATION` | openknight | true |
| `BETTER_AUTH_SECRET` | openknight | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** TypeScript, CSS, Dockerfile, HTML, JavaScript

[View on Railway →](https://railway.com/deploy/openknight)
