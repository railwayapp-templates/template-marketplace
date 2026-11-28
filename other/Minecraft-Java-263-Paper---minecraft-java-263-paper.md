# Deploy Minecraft Java 26.3 (Paper) on Railway

Minecraft Java server, Paper 26.3: whitelist, plugins, mods, saved world

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/minecraft-java-263-paper)

## About

A Minecraft Java Edition server for you and your friends, running Paper (a fast, plugin-friendly server) on Minecraft 26.3. It uses the widely used `itzg/minecraft-server` image, pinned to a tested release. Players join through a public Railway address, and the world is saved on a volume, so it survives restarts and redeploys.

A Minecraft server is one Java process that needs a public TCP port, enough memory and persistent disk for the world. This template sets all of that up: a Railway TCP proxy forwards players to port 25565, a volume at `/data` keeps the world, plugins and settings, and the memory defaults are tuned so an idle server stays cheap. Online mode is on, so only real Minecraft accounts can join, and you can limit the server to your friends with a whitelist. The RCON admin console is enabled with a generated password and stays on Railway's private network. Switch to Vanilla, Fabric, Forge, NeoForge or Purpur by changing one variable.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Minecraft | `itzg/minecraft-server:2026.10.1-java25` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for logs and backups, e.g. Europe/Berlin |
| `OPS` | - | Comma-separated player names that get operator (admin) rights |
| `EULA` | TRUE | Accept the Minecraft EULA (https://aka.ms/MinecraftEULA). The server does not start without TRUE |
| `MODE` | survival | Default game mode: survival, creative, adventure or spectator |
| `MOTD` | A Minecraft server on Railway | Message shown in the multiplayer server list |
| `TYPE` | PAPER | Server type: PAPER (fast, plugins), VANILLA (official), FABRIC or FORGE (mods), PURPUR, NEOFORGE. Changing it on an existing world is at your own risk |
| `VERSION` | 26.3 | Minecraft version, pinned. Set LATEST for the newest release. Versions before 1.20.5 need an older Java image tag (see README) |
| `WHITELIST` | - | Comma-separated player names allowed to join. When set, the whitelist is on and everyone else is refused. Strongly recommended |
| `DIFFICULTY` | normal | peaceful, easy, normal or hard |
| `MAX_MEMORY` | 2G | Maximum Java heap. 2G suits about 5-10 players on Paper. Measured: about 1.5 GB idle, about 2.7 GB with the full 2G heap in use. More players or mods need more (and cost more) |
| `ENABLE_RCON` | true | Enable the RCON admin console (private network only, used by rcon-cli and for clean shutdowns) |
| `INIT_MEMORY` | 512M | Starting Java heap. Kept low so an idle server uses less RAM (Railway bills used memory). The heap grows up to MAX_MEMORY when needed |
| `MAX_PLAYERS` | 10 | Maximum players online at once |
| `ONLINE_MODE` | TRUE | TRUE checks every player against Mojang/Microsoft accounts. Keep TRUE on a public address |
| `RCON_PASSWORD` | (secret) | RCON password (generated). RCON is not exposed publicly |

## Configuration

- **TCP Proxies:** 25565
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/minecraft-java-263-paper)
