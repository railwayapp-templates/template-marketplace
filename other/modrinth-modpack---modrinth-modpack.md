# Deploy modrinth-modpack on Railway

Paste a Modrinth modpack URL — full modded Minecraft server with RCON

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/modrinth-modpack)

## About

Deploy a full modded Minecraft server from any [Modrinth](https://modrinth.com/modpacks) modpack. Paste a pack URL, project slug, or version URL into the one deploy prompt — the server downloads and installs the entire pack (mods, configs, loader) on first start, then boots into a joinable server with RCON enabled.

**[Deploy on Railway](https://railway.com/deploy/modrinth-modpack)**

- **One prompt:** `MODRINTH_MODPACK` — any Modrinth modpack reference: a project page URL (`https://modrinth.com/modpack/...`), a version page URL (pins that exact version), a project slug (`cobblemon-fabric`), or a project ID. The pack install runs on first boot: a light pack boots in about 2 to 5 minutes, larger packs take longer.
- **Java base:** the image pins `itzg/minecraft-server:2026.10.1-java21`. This covers the pack ecosystem for Minecraft 1.20.5 through 1.21.x (Java 21), which is the vast majority of current Modrinth packs. Packs targeting Minecraft 26.x need Java 25: after deploy, swap the service image to `itzg/minecraft-server:2026.10.1-java25` (same digest-pinning pattern) in Settings. Packs are Java-pinned by their mods, so a mismatch crashes at boot with a clear class-version or `depends java` error in the deploy logs.
- **Memory:** `MEMORY` defaults to 4 GB (set `MEMORY` before first deploy for heavy packs). Measured reference: the Cobblemon 1.21.1 pack idles at about 3.7 GB RSS with a 4 GB heap. Guidance: light SMP or performance packs 4 to 6 GB, mid-size packs 6 to 8 GB, big kitchen-sink packs 12 to 16 GB.
- **Cost honesty:** Railway bills 24/7 server uptime by the second. At typical rates, 4 GB 24/7 costs roughly 35 to 45 USD per month, 8 GB roughly 70 to 90 USD per month, 16 GB roughly 150 to 180 USD per month — specialist Minecraft hosts are cheaper for always-on heavy packs. Railway wins for intermittent servers (friend groups playing evenings and weekends) where per-second billing and instant deploy/destroy beat a monthly subscription, and for packs that need to live next to your other services.
- **Persistence:** a volume is mounted at `/data` — world, mods, configs, and loader all survive redeploys and restarts.
- **EULA:** the Minecraft EULA is accepted by the image (`EULA=TRUE`) so the server boots unattended. By hosting a server you accept the [Minecraft EULA](https://account.mojang.com/documents/minecraft_eula).
- **RCON:** enabled on port 25575, internal only. The generated password is in the Variables tab (`RCON_PASSWORD`, random per deploy). Use it with any RCON client or an MCP RCON control template to send commands (`list`, `say`, `whitelist`, backups) without opening the game.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| minecraft | `itzg/minecraft-server:2026.10.1-java21@sha256:07ab333a8542208c4c863a78fd3cf3fd1138d5a2e118306e1a316d202f69ab74` | TCP service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `RCON_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'TYPE=MODRINTH EULA=TRUE MEMORY="${MEMORY:-4G}" MOTD="Modded Modrinth server on Railway" exec /image/scripts/start'`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 25565
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/modrinth-modpack)
