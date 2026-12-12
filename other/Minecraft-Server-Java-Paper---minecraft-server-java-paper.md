# Deploy Minecraft Server (Java, Paper) on Railway

Always-on Minecraft Java server with Paper, saved world and RCON

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/minecraft-server-java-paper)

## About

Minecraft Server (Java, Paper) runs your own always-on Minecraft Java Edition world on Railway. Friends join with the address shown in the deploy logs, the world is saved on a volume, and you can switch to Vanilla, Fabric, Forge or modpacks with one variable.

This template runs the widely used `itzg/minecraft-server` image (pinned) with Paper, a faster drop-in server that supports Bukkit and Paper plugins. The world, settings, plugins and player data live on a volume, so they survive restarts and redeploys, and Railway waits for the server to save the world before replacing it. A Railway TCP proxy gives you a public address.

Before deploying, set `EULA` to `TRUE` to accept the Minecraft End User License Agreement (aka.ms/MinecraftEULA). The server refuses to start without it.

After deploying:

1. Open the Minecraft service's **Deploy Logs** and find the line `[railway] Server address: ...`. You can also see it in **Settings &gt; Networking** (TCP Proxy).
2. In Minecraft (Java Edition), open **Multiplayer &gt; Add Server** and paste that address, including the port.
3. Make yourself an operator: add your player name to `OPS` and redeploy, or run `rcon-cli op ` in the service's shell.

The first start downloads the server and creates the world, which takes one to three minutes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Minecraft | `itzg/minecraft-server:2026.12.0-java25` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Timezone for server logs (for example Europe/Rome). |
| `OPS` | - | Comma-separated player names to make operators (admins). |
| `EULA` | - | Type TRUE to accept the Minecraft EULA (aka.ms/MinecraftEULA). The server won't start without it. |
| `MOTD` | A Minecraft server on Railway | Message shown in the multiplayer server list. |
| `TYPE` | PAPER | Server type: PAPER (fast, plugins), VANILLA, FABRIC, FORGE, NEOFORGE, PURPUR... |
| `VERSION` | LATEST | Minecraft version, for example 1.21.4. LATEST follows new releases. |
| `DIFFICULTY` | normal | peaceful, easy, normal or hard. |
| `MAX_MEMORY` | 3G | Maximum Java heap. Keep it below the service's memory limit. |
| `ENABLE_RCON` | true | Lets you run server commands with rcon-cli (Railway's service shell). |
| `INIT_MEMORY` | 1G | Java heap at start. |
| `MAX_PLAYERS` | 10 | Maximum players online at once. |
| `ONLINE_MODE` | TRUE | TRUE checks players against Mojang accounts. Keep TRUE on a public server. |
| `RCON_PASSWORD` | (secret) | Password for RCON. Generated at deploy. |

## Configuration

- **Start command:** `/bin/sh -c 'echo "[railway] Server address: ${RAILWAY_TCP_PROXY_DOMAIN}:${RAILWAY_TCP_PROXY_PORT}"; exec /image/scripts/start'`
- **TCP Proxies:** 25565
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/minecraft-server-java-paper)
