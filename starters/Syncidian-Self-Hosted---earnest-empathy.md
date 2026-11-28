# Deploy Syncidian Self Hosted on Railway

Self-host Syncidian: Obsidian sync server with SQLite on /data.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/earnest-empathy)

## About

Self-host [Syncidian](https://github.com/shangeethsivan/Syncidian): an open-source Obsidian sync and AI bridge. This template deploys the Go server from GitHub `main`, attaches a persistent volume at `/data` for SQLite and vault files, and exposes HTTP with a `/health` check.

Syncidian stores users, GitHub App settings, and vault data in SQLite on disk. Railway’s container filesystem is empty on every deploy unless you attach a volume — this template provisions `/data` so admins and users survive redeploys.

After deploy, open your Railway URL, create the first admin at `/admin`, and optionally follow [Set up the GitHub App](https://github.com/shangeethsivan/Syncidian/blob/main/docs/github-app.md) for GitHub sign-in or per-user backup.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Syncidian | [shangeethsivan/Syncidian](https://github.com/shangeethsivan/Syncidian) | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SYNCIDIAN_BOOTSTRAP_USER` | (secret) |
| `SYNCIDIAN_BOOTSTRAP_PASSWORD` | (secret) |

## Configuration

- **Volume:** `/data`

**Category:** Starters · **Languages:** Go, HTML, JavaScript, TypeScript, Shell, CSS, Dockerfile, Makefile

[View on Railway →](https://railway.com/deploy/earnest-empathy)
