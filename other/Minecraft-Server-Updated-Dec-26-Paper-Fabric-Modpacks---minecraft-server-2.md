# Deploy Minecraft Server [Updated Dec '26] (Paper, Fabric, Modpacks) on Railway

Minecraft Java server for friends: Paper, Fabric, modpacks, sleeps idle

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/minecraft-server-2)

## About

A Minecraft Java Edition server for you and your friends: Paper by default for speed and plugins, Fabric or Modrinth modpacks with one variable, and your world saved on a persistent volume.

This template runs the popular itzg/minecraft-server image **pinned by digest** (Java 25) with **Paper 26.3** by default. You only type `TRUE` to accept the Minecraft EULA; everything else has sensible defaults you can change with variables (`SERVER_TYPE`, `MC_VERSION`, `MEMORY`, `MAX_PLAYERS`, `WHITELIST`...). Players join through Railway's TCP proxy address. Turn on Railway **Serverless** and the server sleeps when nobody is online and wakes when someone joins, so you mostly pay for play time.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Minecraft | `itzg/minecraft-server:2026.12.0@sha256:a24eddcd8030a3d1debf24ab0a569203838481abf77bcf8225c9ee4254b066b1` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `EULA` | - | Type TRUE to accept the Minecraft EULA (https://aka.ms/MinecraftEULA). The server will not start without it. |
| `RCON_PASSWORD` | (secret) | - |

## Configuration

- **Start command:** `/bin/bash -c 'if [ -z "${MEMORY:-}" ]; then L=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); case "$L" in ""|max|*[!0-9]*) MEMORY=2G;; *) if [ "$L" -lt 900000000 ]; then while true; do echo "Minecraft is NOT started: this service has only $(( L / 1048576 )) MB of RAM. Minecraft needs at least 1 GB: use the Railway Trial or Hobby plan (the Free plan allows 0.5 GB per service)."; sleep 300; done; fi; H=$(( L / 1048576 * 48 / 100 )); [ "$H" -gt 2048 ] && H=2048; [ "$H" -lt 200 ] && H=200; MEMORY="${H}M"; [ "$H" -lt 1024 ] && AIKAR_DEFAULT=false;; esac; echo "[railway] Container RAM limit: $L bytes, Java heap set to $MEMORY (set MEMORY to override)"; fi; export MEMORY TYPE="${SERVER_TYPE:-PAPER}" VERSION="${MC_VERSION:-26.3}" USE_AIKAR_FLAGS="${USE_AIKAR_FLAGS:-${AIKAR_DEFAULT:-true}}" MOTD="${MOTD:-A Minecraft server on Railway}" DIFFICULTY="${DIFFICULTY:-normal}" MODE="${MODE:-survival}" MAX_PLAYERS="${MAX_PLAYERS:-10}" VIEW_DISTANCE="${VIEW_DISTANCE:-8}" SIMULATION_DISTANCE="${SIMULATION_DISTANCE:-6}" ONLINE_MODE="${ONLINE_MODE:-TRUE}" ENABLE_RCON="${ENABLE_RCON:-true}" ENABLE_AUTOPAUSE="${ENABLE_AUTOPAUSE:-FALSE}" TZ="${TZ:-UTC}"; case "$(echo "${EULA:-}" | tr a-z A-Z | tr -d " ")" in TRUE|YES|Y|1) export EULA=TRUE;; *) while true; do echo "Minecraft is NOT started: set the EULA variable to TRUE to accept the Minecraft EULA (https://aka.ms/MinecraftEULA). Railway restarts the service when you change the variable."; sleep 300; done;; esac; exec /image/scripts/start'`
- **TCP Proxies:** 25565
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/minecraft-server-2)
