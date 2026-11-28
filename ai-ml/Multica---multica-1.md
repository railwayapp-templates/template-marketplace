# Deploy Multica on Railway

AI teammates on one board: humans + agents, chat, squads

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/multica-1)

## About

Multica is a self-hosted AI team workspace: issue boards, agent squads, chat with connected agents, GitHub PR tracking, routines, and usage analytics — one place to run a human + AI team.

This template layers deployment wrappers over the pinned official Multica images: the Go backend runs migrations at boot, and the Next.js frontend forwards API, auth, uploads and WebSockets to the backend over Railway's private network. PostgreSQL 18 and uploads each have a persistent volume. The frontend wrapper rewires Next.js's build-time proxy configuration to the runtime private backend origin; merely setting `REMOTE_API_URL` on the official image is insufficient.

&gt; 🔄 **Actively maintained** — latest update **2026-10-28**: bundled PostgreSQL upgraded to 18.6 (from 17.11). The dated change history lives in this repository's `CHANGELOG.md`.

`DATABASE_URL` and the frontend proxy target reference the private database/backend domains. `FRONTEND_ORIGIN` references the frontend's HTTPS domain for Secure cookies and invitation links. The manifest requests generated secrets, but if the existing marketplace card prompts for blank secrets, generate strong unique values; publication of these defaults is being verified separately. After login, create your workspace to become its owner.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| backend | `wotonews/multica:v0.3.29-2` | Database |
| frontend | `wotonews/multica-web:v0.3.29-1` | Worker |
| postgres | `wotonews/postgres:v18.6-1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `JWT_SECRET` | backend | (secret) | Secret used to sign auth tokens. Auto-generated; rotate any time. |
| `DATABASE_URL` | backend | - | PostgreSQL connection string auto-composed from the bundled postgres service. Edit only to bring your own database. |
| `FRONTEND_ORIGIN` | backend | - | Public frontend HTTPS origin for auth cookies and origin checks. Auto-composed from the frontend public domain. |
| `REMOTE_API_URL` | frontend | - | Backend origin for the Next.js server-side proxy, auto-composed over the private network. Do not edit. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Password for the PostgreSQL superuser. Auto-generated; wire-up to the backend happens automatically via reference variables. |

## Configuration

- **Volume:** `/app/data/uploads`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/multica-1)
