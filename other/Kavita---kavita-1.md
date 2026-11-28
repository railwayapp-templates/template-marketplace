# Deploy Kavita on Railway

Self-hosted reading server for manga, comics, books and light novels

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kavita-1)

## About

[Kavita](https://github.com/Kareadita/Kavita) is a fast, feature-rich, self-hosted reading server for manga, comics, books and light novels, with a web reader, collections, reading lists, progress tracking and OPDS support.

This template runs the official `jvmilazz0/kavita:latest` image on port 5000 with a persistent volume at `/kavita/config` that holds the database, covers and settings. On first visit open the generated URL and create the admin account right away (the first account to register becomes the admin, so do this before sharing the link). Libraries are folders on the server's disk: Railway allows one volume per service, so create a library under a folder such as `/kavita/config/library` and add your files there (for example over `railway ssh`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kavita | `jvmilazz0/kavita:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/kavita/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/kavita-1)
