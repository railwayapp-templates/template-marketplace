# Deploy FlowiseAI on Railway

Build AI agents and RAG flows visually. One service, SQLite, admin preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flowiseai-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/flowiseai-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=flowiseai)

[Flowise](https://github.com/FlowiseAI/Flowise) is an open-source visual builder for LLM apps: drag nodes together to make chatbots, AI agents and RAG pipelines over your documents, then call them through an API or embed them in a website. This template runs it on Railway as one service, with its SQLite database, credentials and uploads on a volume, and the admin account created from variables before the app goes online.

This is a community template, not made or supported by FlowiseAI.

A fresh Flowise opens a sign-up page that makes whoever loads it first the owner of the instance. This template closes that gap: on the first boot it starts Flowise on an internal port, creates the admin from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, and only then starts it on the public domain. Sign-up is closed from then on.

It also:

- keeps the database, the encryption key for your stored API keys, logs and uploaded files on a volume
- sizes Node's memory to your plan, so Flowise collects garbage instead of being killed on small plans
- tells Flowise it's behind Railway's proxy, so https and client addresses are read right

**Log in:** open the service's domain and sign in with `ADMIN_EMAIL` and the `ADMIN_PASSWORD` from the Variables tab. Then add your model provider's key under **Credentials** and build a flow.

For heavy traffic, Flowise also runs in queue mode with workers, Postgres and Redis; that's a separate template.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FlowiseAI | `ghcr.io/two-workspaces/flowiseai:6ee0356` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port Flowise listens on. Do not change |
| `ADMIN_EMAIL` | admin@example.com | Email you log in with, set on the first boot. Change it here before deploying, or later in Flowise |
| `ADMIN_PASSWORD` | (secret) | Password for that login, used on the first boot only (change it later in Flowise). 8+ characters with a lowercase and an uppercase letter, a digit and a symbol |
| `TOKEN_HASH_SECRET` | (secret) | Hashes stored tokens. Generated; do not change |
| `JWT_AUTH_TOKEN_SECRET` | (secret) | Signs login tokens. Generated; do not change |
| `EXPRESS_SESSION_SECRET` | (secret) | Signs sessions. Generated; do not change |
| `JWT_REFRESH_TOKEN_SECRET` | (secret) | Signs refresh tokens. Generated; do not change |

## Configuration

- **Healthcheck:** `/api/v1/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.flowise`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/flowiseai-server)
