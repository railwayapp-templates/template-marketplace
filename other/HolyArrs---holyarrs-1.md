# Deploy HolyArrs on Railway

Deploy HolyArrs on Railway. Shows, movies, and music. Always latest.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/holyarrs-1)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/holyarrs-1?referralCode=9uHSFr&utm_medium=integration&utm_source=template&utm_campaign=generic)

HolyArrs is an open-source, all-in-one self-hosted app for your shows, movies, and music. Browse like a streaming app, request a title, and it searches your Sources, applies your Pick rules, sends the release to your downloader, and files it in your library. It ships as a single static Go binary with SQLite inside the image—no PostgreSQL, Redis, or other services required.

Hosting HolyArrs takes one official image (`holyarrs/holyarrs:latest`) and one volume at `/config`. A new deploy or rebuild pulls the newest release rather than a pinned older tag. The app listens on port 6262. The container starts as root only to give `/config` to `PUID:PGID` (defaults `1000:1000`), then drops privileges for good. The volume holds the SQLite databases, settings, the master key (`holyarrs.key`), automatic backups, and logs. There is no default password: the first visitor creates the owner account, then a short setup wizard covers folders, a downloader, and a Source. Health answers at `/healthz` on port 6262.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HolyArrs | `holyarrs/holyarrs:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for the calendar, schedules, and logs. Change to your zone (for example `America/New_York`). |
| `PGID` | 1000 | Group the process runs as. |
| `PUID` | 1000 | User the process runs as. |
| `HOLYARRS_ALLOWED_HOSTS` | - | Host names allowed to reach the app. Add any custom domain here too. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/holyarrs-1)
