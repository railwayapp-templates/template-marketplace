# Deploy Borgitory | (Just Updated) BorgBackup Web UI & API, Scheduled Backups, Admin Pre-Created on Railway

Borgitory BorgBackup web UI and REST API, scheduled backups, rclone

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/borgitory-or-just-updated-borgbackup-web)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the only administrator is created from generated credentials at first boot, public registration is closed before the first request is served, and the repository API takes a session cookie from a normal sign-in. Borgitory is an open-source web interface and REST API for BorgBackup: create and manage Borg repositories, schedule backups, prune archives, check repository integrity and sync to cloud storage with rclone.

This template runs one service, **borgitory** (the web interface and the JSON API behind one public domain), with a volume mounted at `/app/data`. The volume holds the SQLite database, the generated secret key and the default location for repositories, `/app/data/repos`. The image bundles BorgBackup 1.4 and rclone.

**Locked from boot.** A stock Borgitory lets the first visitor to the URL register and become the only user, serves host, environment and database details from `/api/debug/*` to anyone, and listens on a hard-coded port that Railway's proxy and healthcheck never reach. This template's image listens on Railway's `PORT`, creates the administrator from `ADMIN_USERNAME` and `ADMIN_PASSWORD` before the server starts (registration then answers 403), and requires a session on the debug routes.

**What persists.** Users, repository definitions, schedules, job history and the signing key live on the volume, so sessions and credentials survive redeploys. Repositories created under `/app/data/repos` live on the same volume; for real backups point repositories at a remote SSH host or sync them off-site with rclone.

**Limits on Railway.** Browsing archives as a mounted filesystem needs FUSE (`SYS_ADMIN`), which Railway does not grant, so that feature is unavailable. Listing, extracting, pruning, checking and cloud sync work.

**Using the web interface.** Open the public URL and sign in with the `ADMIN_USERNAME` and `ADMIN_PASSWORD` values from the borgitory service variables.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `borgitory` service)
- Private URL: `http://borgitory.railway.internal:8080`
- Credentials: the variables `ADMIN_USERNAME` and `ADMIN_PASSWORD` on the `borgitory` service
- Auth: sign in with `POST /auth/login` (form fields `username`, `password`, `remember_me=true`); the response sets an `auth_token` cookie to send on every `/api` request, and without it the API answers `401`
- Health: `GET /login` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| borgitory | `ghcr.io/bon5co/borgitory-railway:3.0.0@sha256:3d89f5fdb5a3ed9c9ee64590f9a171acd2cd54ffc01bcb19acd6bf284c472375` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |
| `ADMIN_USERNAME` | (secret) |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/borgitory-or-just-updated-borgbackup-web)
