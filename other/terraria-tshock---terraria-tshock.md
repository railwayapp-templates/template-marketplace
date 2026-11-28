# Deploy terraria-tshock on Railway

Terraria dedicated server + TShock: permissions, anti-grief, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/terraria-tshock)

## About

One service, one volume, one TCP proxy. The container runs the official ghcr.io/pryaxis/tshock image (digest-pinned to 6.2.1 for Terraria 1.4.5.8) behind a small wrapper entrypoint that:

- mounts a single Railway volume at /data and points TShock at /data/tshock (config, SQLite user database, logs, crash dumps, backups), /data/worlds, and /data/plugins;
- generates a world on first boot only (a -autocreate flag is passed just while the world file is absent, so a restart can never re-generate an existing world);
- enables the REST API with a per-deploy token and persists it to the volume;
- on SIGTERM, sends the console exit command so the world saves before shutdown (a graceful-save that survives Railway's drain window for typical world sizes).

Players connect through the public TCP proxy hostname and external port shown in the service Networking settings. Port 7777 is the internal game port, not the external one. There is no HTTP surface and no platform healthcheck by design — the game is a fixed-port TCP service — so deployments go active when the container starts; liveness is trivially provable with the REST status endpoint over railway ssh. World generation for a medium world used about 0.5 GB of RAM in validation; budget about 1 GB for comfort.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| terraria | [lNamelessl/terraria-tshock](https://github.com/lNamelessl/terraria-tshock) | Database |

## Configuration

- **TCP Proxies:** 7777
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/terraria-tshock)
