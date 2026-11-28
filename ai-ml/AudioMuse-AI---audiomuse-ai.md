# Deploy AudioMuse-AI on Railway

AI sonic analysis & smart playlists for Navidrome, Jellyfin, Plex, Emby

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/audiomuse-ai)

## About

[AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI) brings AI-powered sonic analysis to your self-hosted music library. It analyzes every track's audio (tempo, key, mood, energy, embeddings) and uses it to generate smart playlists, "instant mix" song paths, similar-song search, clustering and natural-language playlist creation — for **Navidrome, Jellyfin, Emby, Plex, LMS and Lyrion**, even several servers at once.

This template mirrors the official Docker Compose deployment:

| Service | Purpose |
|---|---|
| **audiomuse** | Flask web UI + API (`SERVICE_TYPE=flask`), public HTTPS domain |
| **audiomuse-worker** | Background analysis / clustering queue workers (`SERVICE_TYPE=worker`) |
| **Postgres** | Stores analysis results, configuration and users |

Both app services use the official `ghcr.io/neptunehub/audiomuse-ai` image and connect to Postgres over Railway's private network. Authentication is on by default; a random admin password, JWT secret and API token are generated for every deployment.

**After deploy — do this right away:**
1. Open the **audiomuse** domain. On a fresh install the **Setup Wizard** opens.
2. Connect your media server (URL + credentials/API token) and finish the wizard. Until a media server is configured the wizard is reachable without login, so complete it immediately.
3. Log in as `admin` with the password from the audiomuse service's `AUDIOMUSE_PASSWORD` variable.
4. Start an analysis, then explore playlists, Instant Mix and similar-song search.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| audiomuse-worker | `ghcr.io/neptunehub/audiomuse-ai:latest` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| audiomuse | `ghcr.io/neptunehub/audiomuse-ai:latest` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `API_TOKEN` | audiomuse-worker | (secret) |
| `JWT_SECRET` | audiomuse-worker | (secret) |
| `POSTGRES_USER` | audiomuse-worker | (secret) |
| `AUDIOMUSE_USER` | audiomuse-worker | (secret) |
| `POSTGRES_PASSWORD` | audiomuse-worker | (secret) |
| `AUDIOMUSE_PASSWORD` | audiomuse-worker | (secret) |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `API_TOKEN` | audiomuse | (secret) |
| `JWT_SECRET` | audiomuse | (secret) |
| `POSTGRES_USER` | audiomuse | (secret) |
| `AUDIOMUSE_USER` | audiomuse | (secret) |
| `POSTGRES_PASSWORD` | audiomuse | (secret) |
| `AUDIOMUSE_PASSWORD` | audiomuse | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/audiomuse-ai)
