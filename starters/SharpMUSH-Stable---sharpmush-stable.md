# Deploy SharpMUSH (Stable) on Railway

Deployment Template for a SharpMUSH Server (Stable)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sharpmush-stable)

## About

SharpMUSH is a modern MUSH server for text-based roleplaying games, written in .NET and compatible with PennMUSH softcode. Players connect from any MU* client over telnet, or from a browser through its web portal, which has a web terminal, a wiki, scene logs and an admin area.

The template runs three services. `edge` holds every player's connection, along with the web front and the message bus. `server` runs the game, with the world stored on its volume. `renderer` formats output for each client. Railway gives the portal a domain and telnet a TCP proxy address. Until you open the setup link in the edge's deploy log and claim the admin account, the game stays locked. Updating `server` or `renderer` keeps players connected, but updating `edge` disconnects everyone, so automatic updates stay off. The world is copied to the volume every six hours.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| edge | `sharpmush/sharpmush-edge:latest` | TCP service |
| renderer | `sharpmush/sharpmush-renderer:latest` | Worker |
| server | `sharpmush/sharpmush-server:latest` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | edge | 8000 | HTTP Port |
| `Rendering__Address` | edge | - | Port and Location of Renderer |
| `SHARPMUSH_SERVER_ADDRESS` | edge | - | Port and Location of the main Server |
| `SHARPMUSH_TRUSTED_PROXIES` | edge | 0.0.0.0/0 ::/0 | Trusted Proxies |
| `Rendering__Address` | renderer | - | Port Address |
| `PORT` | server | 8080 | Web Port |
| `NATS_URL` | server | - | NATS Message Queue Address |
| `Wiki__AssetRoot` | server | /data/wiki-assets | Wiki Assets (Images etc) |
| `SHARPMUSH_BACKUP_KEEP` | server | 2 | How many SharpMUSH Backups to keep |
| `SHARPMUSH_BACKUP_PATH` | server | /data/backup | Location for Local Server Backups |
| `SHARPMUSH_LIGHTNING_PATH` | server | /data/lightning | LMDB Data Location (server data) |
| `SHARPMUSH_LIGHTNING_SYNC` | server | periodic | Sync Type for LMDB |
| `SHARPMUSH_BACKUP_INTERVAL` | server | 6h | How often LMDB does a local backup |
| `ForwardedHeaders__KnownNetworks__0` | server | 0.0.0.0/0 | Forwarded Headers |
| `ForwardedHeaders__KnownNetworks__1` | server | ::/0 | Forwarded Headers #2 |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 4201
- **Volume:** `/data`

**Category:** Starters

[View on Railway →](https://railway.com/deploy/sharpmush-stable)
