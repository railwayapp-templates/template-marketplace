# Deploy Terraria TShock Server on Railway

Password-protected Terraria 1.4.5.8 server with persistent worlds.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/terraria-tshock-server)

## About

Run a password-protected Terraria 1.4.5.8 world using TShock 6.2.1. This community template exposes the game through Railway's TCP proxy and stores worlds, TShock accounts, configuration, logs and plugins on a persistent volume. The generated server password protects joining; the REST API is disabled.

TShock adds player accounts, permissions, moderation commands and plugin support to a Terraria dedicated server. This deployment runs one server and one world with eight player slots by default. First boot generates a small classic world, which can take several minutes. A private HTTP readiness endpoint becomes healthy once the game port accepts connections. The launcher runs TShock without root privileges and requests a save before stopping on redeploy. Use a matching Terraria 1.4.5.8 client. This is a TShock server, with no tModLoader modpack or promised console/mobile cross-play compatibility.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Terraria | [baranberkay96/terraria-tshock-railway](https://github.com/baranberkay96/terraria-tshock-railway) (branch: main) (root: /services/tshock) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Private readiness HTTP port; keep 8080, with no public HTTP domain. |
| `DIFFICULTY` | 0 | New worlds only: 0 classic, 1 expert, 2 master, 3 journey. |
| `WORLD_NAME` | Railway | New world display name, 1–40 ASCII letters, numbers, spaces, underscores or hyphens. |
| `WORLD_SIZE` | 1 | New worlds only: 1 small, 2 medium, 3 large; small uses the least RAM. |
| `MAX_PLAYERS` | 8 | Maximum concurrent players, 1–32; more players require more RAM and CPU. |
| `SERVER_PASSWORD` | (secret) | Generated game join password; use 16–128 printable ASCII characters when overriding. |

## Configuration

- **Healthcheck:** `/health`
- **TCP Proxies:** 7777
- **Volume:** `/data`

**Category:** Other · **Tags:** terraria, tshock, game-server, multiplayer · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/terraria-tshock-server)
