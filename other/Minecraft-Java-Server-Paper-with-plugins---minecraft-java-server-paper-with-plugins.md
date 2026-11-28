# Deploy Minecraft Java Server (Paper) with plugins on Railway

Paper Minecraft Java server with plugin support and a persistent world

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/minecraft-java-server-paper-with-plugins)

## About

Run your own Paper Minecraft Java server on Railway and play with friends from the normal Minecraft Java Edition multiplayer menu. The world, configs and plugins are kept on a volume, the server saves the world before every restart, and you choose the Minecraft version, memory, operators and whitelist from the service Variables.

The template runs the open source `itzg/minecraft-server:latest` image (https://github.com/itzg/docker-minecraft-server) as one Railway service. The Minecraft server listens on port 25565, and Railway's TCP proxy gives it a public address that players connect to. A volume is mounted at `/data` for the world and all server files, so nothing is lost on restarts and redeploys, and the server gets time to save before Railway stops it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Minecraft Paper Server | `itzg/minecraft-server:latest` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for server logs, for example Europe/Berlin. |
| `OPS` | - | Your Minecraft username, to make you an operator. Separate several names with commas. |
| `EULA` | - | Type TRUE to accept the Minecraft EULA (https://aka.ms/MinecraftEULA). The server does not start until you do. |
| `MOTD` | A Minecraft server on Railway | Message shown under the server name in the multiplayer list. |
| `TYPE` | PAPER | Server software. Leave as is for this template. |
| `MEMORY` | - | Fixed Java heap size, for example 4G. Leave empty to use 75% of the service memory automatically. |
| `VERSION` | LATEST | Minecraft version, for example 1.21.11. LATEST picks the newest release. |
| `WHITELIST` | - | Usernames allowed to join, separated by commas. Leave empty for an open server. |
| `DIFFICULTY` | normal | peaceful, easy, normal or hard. |
| `JVM_XX_OPTS` | -XX:MaxRAMPercentage=75 | Sizes the Java heap from the service memory when MEMORY is empty. |
| `MAX_PLAYERS` | 10 | Maximum number of players online at once. |
| `ONLINE_MODE` | TRUE | TRUE checks every player against Mojang accounts. Keep TRUE for a public server. |
| `USE_AIKAR_FLAGS` | true | Tuned Java garbage collection flags for smoother ticks. |

## Configuration

- **TCP Proxies:** 25565
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/minecraft-java-server-paper-with-plugins)
