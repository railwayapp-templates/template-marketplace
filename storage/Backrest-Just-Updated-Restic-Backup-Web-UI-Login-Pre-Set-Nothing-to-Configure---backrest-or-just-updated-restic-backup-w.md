# Deploy Backrest | (Just Updated) Restic Backup Web UI, Login Pre-Set, Nothing to Configure on Railway

Backrest restic backup web UI and API, login and repo storage preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/backrest-or-just-updated-restic-backup-w)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. Backrest, the web UI and API that schedules and runs restic backups, comes up with the admin login already created from a generated password, a volume that keeps its configuration, history and a default repository folder across redeploys, and a public HTTPS address. The contract below lists every address, variable name and one script that registers a restic repository and lists its snapshots.

Backrest here is the official `garethgeorge/backrest` image, version 1.14.1, a self-hosted orchestrator around the restic backup tool. You point it at a restic repository (a local folder, S3, Backblaze B2, SFTP or anything rclone supports), add plans with schedules and retention, and it runs backups, prunes, checks and restores, with a UI to browse snapshots.

This template runs one service from a wrapper image pinned by digest. The wrapper makes Backrest listen on Railway's port, writes the admin user into its config before the first request (so there is no first-visit "create a user" screen that whoever finds the URL first could claim), and keeps everything on the single volume mounted at `/var/lib/backrest`: configuration, task history, the restic cache and a `repos/` folder for local repositories. The admin user is `admin` and its password is `BACKREST_ADMIN_PASSWORD`, generated at deploy time; changing the variable and redeploying changes the password.

Backrest backs up files that the Backrest process can read. On Railway that means data in this service's own volume, or data pulled over the network. To back up another Railway service's volume, run a restic or database dump job that writes into a repository on S3 or B2, and use this Backrest to schedule, prune, verify and restore from that repository. Use an object-storage repository for anything you cannot lose: a local repository on the same volume protects against deleted files, not against losing the volume.

### Agent contract

- Public URL: `BACKREST_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`)
- Private URL: `http://backrest.railway.internal:8080`
- Credentials: `BACKREST_ADMIN_PASSWORD` (generated, 32 characters); the user name is `admin`
- Auth: HTTP basic auth with user `admin` and password `$BACKREST_ADMIN_PASSWORD` on every `/v1.Backrest/*` call (JSON over HTTP POST, `Content-Type: application/json`)
- Health: `GET /` returns 200 without authentication; API calls without credentials return 401

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| backrest | `ghcr.io/bon5co/backrest-railway:latest@sha256:0ef479179420b159771d0370d9248801bf0b1a0645a2c732aca5bc87cf695910` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `BACKREST_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/backrest`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/backrest-or-just-updated-restic-backup-w)
