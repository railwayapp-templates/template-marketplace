# Deploy PantryKind on Railway

Self-hosted pantry tracker with recipes, meal plans and shopping

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-pantrykind-pantry-tracker)

## About

PantryKind is a self-hosted pantry tracker with dated stock batches, recipe matching, a weekly meal plan and shared shopping lists. This Railway template runs the upstream app on one service with SQLite storage.

PantryKind is an MIT-licensed, self-hosted kitchen companion for tracking pantry batches, recipes and shopping lists on a server you control. Railway handles the container, domain and volume.

The template generates a SECRET_KEY and owner password on deploy and closes public sign-up by default. Inbox reminders run inside the same container.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pantrykind | `ghcr.io/onepush-dev/pantrykind:aa2b5a0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SECRET_KEY` | (secret) | Django secret key (generated per deploy, 48 chars) used to sign sessions and CSRF tokens; keep it private. |
| `PANTRYKIND_OWNER_PASSWORD` | (secret) | Generated password for the owner account (username: owner); re-synced on every restart. |

## Configuration

- **Healthcheck:** `/healthz/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-pantrykind-pantry-tracker)
