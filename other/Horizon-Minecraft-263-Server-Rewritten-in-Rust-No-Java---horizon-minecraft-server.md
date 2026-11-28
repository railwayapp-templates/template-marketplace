# Deploy Horizon | Minecraft 26.3 Server Rewritten in Rust, No Java on Railway

Minecraft 26.3 server rewritten in Rust: no Java, a quarter of the RAM

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/horizon-minecraft-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/horizon-minecraft-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=horizon-minecraft-server)

[Horizon](https://playhorizon.dev) is Minecraft: Java Edition 26.3 rewritten in Rust. It is one native program with no Java, checked against vanilla by 281 differential harnesses. This template runs its dedicated server, `horizon-server`, on Railway. Vanilla 26.3 clients join it like any other server, it is ready a few seconds after boot, and it idles at about 0.6 GB of memory, where a Java server with a 4 GB heap uses 3 to 4 GB.

It's one service, a Railway volume for the world, and a TCP proxy for players.

- **Your own game files.** Horizon contains nothing of Mojang's and never downloads it, so the server runs on the files your Horizon launcher prepared from your own copy of Minecraft. Zip that folder, put it at a download link, and the server copies it onto its volume on first boot (about 15 MB to download).
- **Whitelisted from the start.** The server is created with your Minecraft names on the whitelist and the first one as operator, so strangers who find the address can't join.
- **Cheap when nobody plays.** With no players online the world pauses after 60 seconds, and memory stays around 0.6 GB.
- **Safe redeploys.** On a redeploy the server saves the world and stops cleanly first. Automatic backups run every 6 hours, and the last 12 are kept.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Horizon | [two-workspaces/horizon](https://github.com/two-workspaces/horizon) (root: /) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HORIZON_EULA` | - | Type true to accept the Minecraft EULA (https://aka.ms/MinecraftEULA); the server is created once you do |
| `HORIZON_ONLINE` | true | true checks Minecraft accounts (vanilla clients); false lets Horizon's own client join, read the README first |
| `HORIZON_PLAYERS` | - | Minecraft names allowed to join, separated by commas; the first one is the operator |
| `HORIZON_RESOURCES_URL` | - | Download link to a .zip or .tar.gz of the 26.3 folder your Horizon launcher prepared (see the README) |

## Configuration

- **TCP Proxies:** 25565
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/horizon-minecraft-server)
