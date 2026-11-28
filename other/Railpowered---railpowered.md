# Deploy Railpowered on Railway

Minecraft Java server that sleeps when idle and wakes when a friend joins.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/railpowered)

## About

Railpowered runs one Minecraft: Java Edition server for you and your friends. It sleeps when nobody is online and wakes up when a friend joins, so the Java process only runs while people are playing. Everything is managed from a web dashboard: no SSH, no config files, no mod-loader installers.

The template creates one service built from the repository's Dockerfile, with a volume at `/server/data` for worlds, backups and settings, a TCP proxy on port 25565 for players, and an HTTPS domain for the dashboard. Your dashboard password is `ADMIN_KEY`: a random one is generated for you and shown in the service's Variables. The dashboard comes up within seconds and the first Minecraft download runs in the background. Share the join address the dashboard shows. The first friend who joins wakes the server, and after 10 minutes with nobody online it saves the world and goes back to sleep. A redeploy saves the world before the container stops.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Minecraft | [rndaom/Railpowered](https://github.com/rndaom/Railpowered) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Dashboard HTTP port. Leave as 8080. |
| `ADMIN_KEY` | - | Dashboard password, generated for you. Find it in the service's Variables after deploying, or replace it with your own long passphrase (20+ characters). Weak keys are refused. Anyone who has it controls your server. |
| `AUTO_START` | false | true starts Minecraft when the container boots. false waits until a player joins or you press Start. The dashboard setting overrides this. |
| `SERVER_TYPE` | vanilla | First deploy only: vanilla, fabric or forge (Forge needs a specific MINECRAFT_VERSION, 1.6.1 or newer). Add modpacks or other versions later from the dashboard. |
| `IDLE_TIMEOUT` | 600 | Seconds with nobody online before Minecraft goes to sleep (600 = 10 minutes, 0 = never, at most 86400 = one day). The dashboard setting overrides this. |
| `MC_MAX_MEMORY` | auto | Java heap limit: auto (fits the container, at most 2G) or a size such as 3G. Keep it below the service's memory limit. |
| `MC_MIN_MEMORY` | 256M | Java heap reserved at start, such as 256M or 1G. Must not exceed MC_MAX_MEMORY. |
| `MINECRAFT_VERSION` | latest | First deploy only: the Minecraft version to start with (latest, or a version such as 1.21.1). Change versions later from the dashboard. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 25565
- **Volume:** `/server/data`

**Category:** Other · **Languages:** Python, JavaScript, CSS, HTML, Shell, Dockerfile, TypeScript

[View on Railway →](https://railway.com/deploy/railpowered)
