# Deploy Terraria on Railway

Terraria server (1.4.5) with the world on a volume, saved on every stop

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/terraria)

## About

This template runs a [Terraria](https://terraria.org) dedicated server (vanilla, 1.4.5.7 as I write this) so you and your friends can play in the same world without anyone hosting from their own PC. It uses [brammys/terraria](https://github.com/BrammyS/Terraria), which is built from the official server download on terraria.org. The world is stored on a Railway volume, and the address and password your friends need are in the Variables tab.

After the deploy, open the Variables tab of the `terraria` service. In Terraria, choose Multiplayer, Join via IP, type `SERVER_ADDRESS`, then `SERVER_PORT`, then the password from `TERRARIA_PASSWORD`. The first start creates a medium world called `railway`.

I picked this image over the better-known ones because it saves the world when the container stops. Railway stops the container on every redeploy and every variable change, and a server that just gets killed loses everything since its last save. This image sends the server its `exit` command instead, and `RAILWAY_DEPLOYMENT_DRAINING_SECONDS` gives it 30 seconds before Railway kills it. In my test the old container logged "Saving before exit..." and the new one loaded the same world 3 seconds after starting.

I tested it on Railway by speaking Terraria's own network protocol through the TCP proxy. A client on 1.4.5.7 got the password prompt, a wrong password was refused with "Incorrect password", and a client on 1.4.4.9 was told it's on a different version. With nobody online, a medium world used 0.86 GB of RAM, about $9 a month at Railway's RAM price; creating it peaked at 1.7 GB.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| terraria | `brammys/terraria:latest` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SERVER_PORT` | - | and then this port |
| `TERRARIA_MOTD` | A Terraria server on Railway | Message shown to players when they join |
| `TERRARIA_SEED` | - | Optional seed for a new world |
| `SERVER_ADDRESS` | - | In Terraria: Multiplayer, Join via IP, enter this address |
| `TERRARIA_WORLD` | railway | World name. A new name creates a new world next to the old one |
| `TERRARIA_CONFIG` | /worlds/serverconfig.txt | Server config, kept on the volume |
| `TERRARIA_PASSWORD` | (secret) | Players type it when they join (generated). Delete the variable for an open server |
| `TERRARIA_AUTOCREATE` | 2 | Size of a new world: 1 small, 2 medium, 3 large |
| `TERRARIA_DIFFICULTY` | 0 | Difficulty of a new world: 0 classic, 1 expert, 2 master, 3 journey |
| `TERRARIA_MAXPLAYERS` | 8 | Player slots |

## Configuration

- **Start command:** `/bin/bash -c 'mkdir -p /worlds && printf "difficulty=%s\n" "${TERRARIA_DIFFICULTY:-0}" > "$TERRARIA_CONFIG" && exec /entrypoint.sh'`
- **TCP Proxies:** 7777
- **Volume:** `/worlds`

**Category:** Other · **Tags:** terraria, game-server, multiplayer

[View on Railway →](https://railway.com/deploy/terraria)
