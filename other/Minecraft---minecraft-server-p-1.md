# Deploy Minecraft on Railway

Minecraft Java server: Paper plugins, Fabric or Forge mods, or a modpack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/minecraft-server-p-1)

## About

This template runs a Minecraft Java server, by default on [Paper](https://papermc.io), using [itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server), a Docker image with over 400 million pulls. It can also run Fabric or Forge with your own mods, or a whole modpack from Modrinth. The world is stored on a Railway volume, and the address your friends type into Minecraft is ready in the Variables tab.

I made it because the Minecraft templates on Railway are old or unreliable: the busiest one had a health score of 58 when I last checked (November 2026), and several others are below 35. This one tracks the itzg image's `stable` tag, so new Minecraft and Paper versions work without a template update.

The deploy form asks for one thing: type `TRUE` in `EULA` to accept the [Minecraft EULA](https://aka.ms/MinecraftEULA). The server doesn't start without it.

When the deploy is done, copy `SERVER_ADDRESS` from the Variables tab of the `minecraft` service (it looks like `something.proxy.rlwy.net:12345`). In Minecraft, open Multiplayer, Add Server, and paste it.

In my last test (Paper 26.3, November 2026) a Server List Ping, which is what the Multiplayer screen sends, answered in about half a second with the version and player count. After a restart the server was ready 18 seconds after the container started and loaded the same world from the volume. An empty Paper server used 1.16 GB of RAM on a Hobby plan, about $12 a month at Railway's RAM price; on the 1 GB trial it used 0.86 GB. The heap starts small and grows as players load chunks, so the bill follows how much the server is used.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| minecraft | `itzg/minecraft-server:stable` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for logs |
| `OPS` | - | Optional: your Minecraft username, made an operator on first start |
| `EULA` | - | Type TRUE to accept the Minecraft EULA (https://aka.ms/MinecraftEULA). The server won't start without it. |
| `MOTD` | A Minecraft server on Railway | Message shown in the server list |
| `TYPE` | PAPER | PAPER (plugins), FABRIC, FORGE, NEOFORGE, VANILLA, or MODRINTH to run the modpack in MODRINTH_MODPACK |
| `VERSION` | LATEST | Minecraft version, e.g. LATEST or 1.21.8 |
| `WHITELIST` | - | Comma-separated usernames allowed when the whitelist is on |
| `DIFFICULTY` | normal | peaceful, easy, normal or hard |
| `MAX_MEMORY` | 50% | Heap limit as a share of the service's RAM, so it fits any plan; Java needs the rest. Or a fixed size like 4G |
| `INIT_MEMORY` | 25% | Heap at start, as a share of the service's RAM. Kept low so an empty server uses less |
| `MAX_PLAYERS` | 10 | Player slots |
| `ONLINE_MODE` | TRUE | Check accounts against Mojang. Keep TRUE unless you know why not |
| `RCON_PASSWORD` | (secret) | Password for rcon-cli (open a shell with railway ssh, then run rcon-cli) |
| `VIEW_DISTANCE` | 10 | Chunks sent to players. Lower it if the server lags |
| `SERVER_ADDRESS` | - | Paste this into Minecraft: Multiplayer > Add Server |
| `ENABLE_WHITELIST` | FALSE | Set TRUE and fill WHITELIST to keep strangers out |
| `MODRINTH_MODPACK` | - | With TYPE=MODRINTH: a modpack from modrinth.com, its name in the URL or the URL itself (e.g. cobblemon-fabric). Packs for Minecraft 1.21 need Java 21: set the image to itzg/minecraft-server:java21 in Settings, Source |
| `MODRINTH_PROJECTS` | - | Plugins or mods from modrinth.com, comma-separated (e.g. luckperms,chunky). They must fit TYPE: plugins for PAPER, mods for FABRIC/FORGE |
| `MODRINTH_DOWNLOAD_DEPENDENCIES` | required | Also install the mods that MODRINTH_PROJECTS entries need |

## Configuration

- **TCP Proxies:** 25565
- **Volume:** `/data`

**Category:** Other · **Tags:** minecraft, paper, game-server, java

[View on Railway →](https://railway.com/deploy/minecraft-server-p-1)
