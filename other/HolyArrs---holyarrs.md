# Deploy HolyArrs on Railway

One self-hosted app for shows, movies, and music. 18 MB, no database.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/holyarrs)

## About

HolyArrs is an open-source, all-in-one media app: shows, movies, and music with built-in searching, downloading, and playback in one web app. It ships as a single static Go binary in an 18 MB image, keeps everything in SQLite, and needs no external database.

Hosting HolyArrs takes one 18 MB service and one volume. The container starts as root, hands the `/config` directory to its app user, and never keeps running as root. That single `/config` volume holds everything: the SQLite libraries, the master key, automatic backups, and logs. The first boot serves a sign-in page — create the owner account, then add Library folders, a Torznab Source, and a qBittorrent Web UI from the in-app settings. The same web app then searches, downloads, and plays your shows, movies, and music. Health answers at `/healthz` on port `6262`, and the process targets about 384 MiB of memory by itself.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| holyarrs | `holyarrs/holyarrs:1.2.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Recommended. Time zone for the calendar, schedules, and timestamps. Change to the deployer's zone. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/holyarrs)
