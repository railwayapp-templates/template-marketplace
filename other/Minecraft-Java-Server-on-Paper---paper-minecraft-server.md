# Deploy Minecraft Java Server on Paper on Railway

Host a Minecraft Java server on Paper with your world saved on a volume.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paper-minecraft-server)

## About

![PaperMC logo](https://assets.papermc.io/brand/papermc_logo.512.png)

Run your own Minecraft Java Edition server on Paper, the high-performance server software with **12,000+ GitHub stars**, using the popular `itzg/minecraft-server` image (**14,000+ stars**). Your world is saved on a volume and the address your friends paste into Minecraft is ready in the Variables tab. Realms for Java costs $7.99/month with a small player cap — on Railway you choose the plugins, players and settings.

---

A Minecraft server needs a machine that stays on, a public TCP port, enough memory for Java, regular backups and a way to update the game. Home hosting means port forwarding and a PC left running; free hosts make you wait in a queue and shut down when nobody's online.

On Railway, the server runs 24/7 behind a TCP proxy with its own address, the world lives on a persistent volume, and `itzg/minecraft-server` downloads and updates Paper for you. Change the version, difficulty or player count from variables and redeploy.

**You must accept the Minecraft EULA.** Set `EULA` to `TRUE` before the first start, or the server won't run. This is an unofficial community server template, not a Mojang or Microsoft product. Turn on the whitelist if you don't want strangers joining.

Typical cost: **~$10–25/month** on Railway while the server runs, depending on memory (2–4 GB suits a small group). Minecraft Realms Java is $7.99/month for a few friends, and free hosts like Aternos queue you and stop when the server is empty.

---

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
| `TYPE` | PAPER | Server type: PAPER, VANILLA, FABRIC, FORGE, PURPUR and more (see itzg docs) |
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

## Configuration

- **TCP Proxies:** 25565
- **Volume:** `/data`

**Category:** Other · **Tags:** minecraft, paper, game-server, java

[View on Railway →](https://railway.com/deploy/paper-minecraft-server)
