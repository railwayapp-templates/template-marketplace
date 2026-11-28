# Deploy OpenTTD on Railway

Private OpenTTD server with persistent worlds and TCP multiplayer.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openttd)

## About

Host a private OpenTTD 15.3 transport simulation world with a generated game password, persistent saves, and direct connections through Railway's TCP proxy. This community template includes the free OpenGFX 8.0 graphics set. Friends can build railways, run competing transport companies, or cooperate without purchasing or uploading Transport Tycoon Deluxe assets.

OpenTTD is an open source transport management game. This deployment runs one dedicated server with a 256×256 world, pauses when no active players remain, saves a checkpoint every minute, and saves before graceful shutdown. It restores the newest saved game after a redeploy. Railway provides TCP forwarding for gameplay, but no public UDP; use a direct connection to the proxy hostname and assigned port. Public discovery, invite codes, relay connections, admin networking, and remote console are disabled. The server password controls game access; share it only with invited players. Install OpenTTD 15.3 on each player's computer.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenTTD | [baranberkay96/openttd-railway](https://github.com/baranberkay96/openttd-railway) (branch: main) (root: /services/openttd) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Private readiness HTTP port; no public HTTP domain. |
| `MAX_CLIENTS` | 16 | Maximum simultaneous players, from 2 to 64. Invalid values use 16. |
| `SERVER_NAME` | Railway OpenTTD | Game name (1–60 ASCII letters, digits, spaces, ., _, or -). |
| `SERVER_PASSWORD` | (secret) | Generated game password; share only with invited players (16–32 ASCII letters, digits, _ or -). |
| `SAVE_INTERVAL_SECONDS` | 60 | Checkpoint interval in real seconds, from 10 to 3600. Invalid values use 60. |

## Configuration

- **Healthcheck:** `/health`
- **TCP Proxies:** 3979
- **Volume:** `/data`

**Category:** Other · **Tags:** game-server, openttd, simulation, multiplayer · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/openttd)
