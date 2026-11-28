# Deploy modpack-paste-server on Railway

Paste a Modrinth modpack URL, get a live modded Minecraft server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/modpack-paste-server)

## About

Deploy this template and Railway builds one container from a digest pinned Dockerfile: the upstream itzg Minecraft server image plus a static busybox httpd for the status surface. The only input that matters is MODPACK_URL. Everything else (loader detection, mod download, world creation, EULA, ports) is handled inside the container.

Hosting here means one always-on service with a Railway volume mounted at /data. That volume is the whole server state: world saves, mods, configs, server properties, logs, and the RCON password. Redeploys and variable changes keep it, which is why changing packs does not wipe the world.

The container exposes three ports. Port 8080 serves the status page, the health route, and the ready route, and is what the platform healthcheck targets. Port 25565 is Minecraft game traffic and needs a TCP proxy before players can connect from outside Railway. Port 25575 is RCON for console access and also needs a TCP proxy if you want it.

Memory is the main cost driver. Modded servers keep a large heap resident, so plan on 4 to 8 GB for a real pack. The default is 6 GB and is set through the MEMORY variable. Railway charges by the minute while the service runs, so stopping the service is the fastest way to cut cost between play sessions; the world stays on the volume.

Restarts are handled by the platform restart policy, ON_FAILURE with 10 retries. If a pack fails to install, the container exits, restarts a limited number of times, and the server log at /data/logs/latest.log keeps the reason. Configuration problems that are not crashes (no pack URL, CurseForge without a key) do not exit at all: the supervisor keeps serving a guided status page so the deploy stays healthy while you fix the variable.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| modpack-paste-server | [lNamelessl/modpack-paste-server](https://github.com/lNamelessl/modpack-paste-server) | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/modpack-paste-server)
