# Deploy Velocity Minecraft Network (Paper Lobby) on Railway

Minecraft proxy with a private Paper lobby and modern player forwarding.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/velocity-minecraft-network-paper-lobby)

## About

Deploy a community Minecraft Java Edition network with Velocity 4.3.1 and a working Paper 26.3 lobby. Players connect to one public TCP address. The lobby stays on Railway's private network, with authenticated modern forwarding and persistent worlds. Explicit Minecraft EULA acceptance and a paid Minecraft account for players are required.

Velocity authenticates players with Minecraft's account services and forwards their identity to the Paper lobby using a generated shared secret. The lobby runs in offline mode specifically for this proxy arrangement; it has no public TCP proxy or public HTTP domain. Both services use Java 25 and separate persistent volumes. Paper creates a playable survival world on first start. You can later add compatible Paper servers as private backends. This is a small complete network, with no bundled web panel, arbitrary operator accounts, or plugins that you must configure before playing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Velocity | [baranberkay96/velocity-minecraft-network-railway](https://github.com/baranberkay96/velocity-minecraft-network-railway) (branch: main) (root: /services/velocity) | Database |
| Lobby | [baranberkay96/velocity-minecraft-network-railway](https://github.com/baranberkay96/velocity-minecraft-network-railway) (branch: main) (root: /services/paper) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `EULA` | Velocity | - | References explicit Minecraft EULA acceptance on Lobby; never accepted automatically. |
| `MOTD` | Velocity | - | Multiplayer server list message; at most 200 characters. |
| `PORT` | Velocity | 8080 | Private supervisor HTTP port used by Railway healthchecks; keep 8080. |
| `HEAP_MB` | Velocity | 384 | Maximum Java heap in MiB; proxy default 384, separate from container overhead. |
| `MAX_PLAYERS` | Velocity | - | Displayed player capacity; references the lobby setting. |
| `BACKEND_HOST` | Velocity | - | Private lobby hostname; never point to a public TCP proxy. |
| `FORWARDING_SECRET` | Velocity | (secret) | Shared modern-forwarding secret; reference the Lobby generated variable. |
| `EULA` | Lobby | - | REQUIRED: enter true only after accepting https://aka.ms/MinecraftEULA. |
| `MOTD` | Lobby | A Minecraft network on Railway | Multiplayer message, at most 200 characters; Velocity passes through this backend status. |
| `PORT` | Lobby | 8080 | Private supervisor HTTP port used by Railway healthchecks; keep 8080. |
| `HEAP_MB` | Lobby | 2048 | Maximum Java heap in MiB; allocate at least 3-4 GB container RAM including Java overhead. |
| `MAX_PLAYERS` | Lobby | 20 | Maximum concurrent players, from 1 through 1000. |
| `VIEW_DISTANCE` | Lobby | 6 | Chunk view distance, 2-16; lower values reduce world CPU and RAM. |
| `FORWARDING_SECRET` | Lobby | (secret) | Generated shared modern-forwarding secret; 32-128 letters, digits, underscores or hyphens. |
| `WHITELIST_ENABLED` | Lobby | false | Set true to require the persisted Paper whitelist; no accounts or operators are added automatically. |
| `SIMULATION_DISTANCE` | Lobby | 4 | Chunk simulation distance, 2-16. |

## Configuration

- **Healthcheck:** `/health`
- **TCP Proxies:** 25565
- **Volume:** `/data`

**Category:** Other · **Tags:** minecraft, velocity, paper, game-server, network · **Languages:** Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/velocity-minecraft-network-paper-lobby)
