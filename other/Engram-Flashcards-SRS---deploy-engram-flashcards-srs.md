# Deploy Engram Flashcards (SRS) on Railway

Self-hosted spaced-repetition flashcards with FSRS and Anki import

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-engram-flashcards-srs)

## About

This template deploys Engram Flashcards (SRS), a self-hosted spaced-repetition flashcard server with FSRS scheduling and Anki-compatible .apkg import and export.

This template runs Engram Flashcards (SRS), a flashcard server built on the unmodified upstream Engram v0.3.0 image under AGPL-3.0. Keep one replica because the database is SQLite. If you add a custom domain, update BASE_URL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| engram | `ghcr.io/onepush-dev/engram-srs:v0.3.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `BASE_URL` | - | Public HTTPS address of the app, used for email links and OIDC redirects |
| `ENCRYPTION_KEY` | - | 32-byte base64 key that encrypts stored secrets; keep it, generated per deploy |
| `SESSION_SECRET` | (secret) | Secret that signs session cookies, generated per deploy |
| `ENGRAM_ADMIN_PASSWORD` | (secret) | Password for the admin account, generated per deploy and used once on first boot |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-engram-flashcards-srs)
