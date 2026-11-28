# Deploy Terraria Dedicated Server on Railway

Terraria dedicated server with a persistent world, join from Steam or GOG

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/terraria-dedicated-1)

## About

Run your own Terraria dedicated server on Railway and play with friends from the Join via IP menu on Steam or GOG. The world is created on the first start and kept on a volume, so it survives restarts and redeploys, and you choose the world name, size, difficulty and join password from the service Variables.

The template runs the open source `passivelemon/terraria-docker:terraria-latest` image (https://github.com/PassiveLemon/terraria-docker) as one Railway service. The Terraria server listens on port 7777, and Railway's TCP proxy gives it a public address that players connect to. A volume is mounted at `/opt/terraria/config` for the world and all server files, so nothing is lost on restarts and redeploys, and the server gets time to save before Railway stops it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Terraria Server | `passivelemon/terraria-docker:terraria-latest` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MOTD` | - | Message players see when they join. |
| `SEED` | - | Optional seed for the new world. |
| `PASSWORD` | (secret) | Password players need to join. Leave empty for an open server. |
| `WORLDNAME` | World | World name. A new world is created on first start if none with this name exists. |
| `AUTOCREATE` | 2 | Size of the new world: 1 small, 2 medium, 3 large. Never set it smaller than an existing world. |
| `DIFFICULTY` | 0 | Difficulty of the new world: 0 classic, 1 expert, 2 master, 3 journey. |
| `MAXPLAYERS` | 8 | Maximum number of players online at once. |

## Configuration

- **TCP Proxies:** 7777
- **Volume:** `/opt/terraria/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/terraria-dedicated-1)
