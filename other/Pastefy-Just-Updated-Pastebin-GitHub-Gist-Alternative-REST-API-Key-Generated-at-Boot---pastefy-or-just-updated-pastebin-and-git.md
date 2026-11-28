# Deploy Pastefy | (Just Updated) Pastebin & GitHub Gist Alternative, REST API Key Generated at Boot on Railway

Pastefy self-hosted pastebin with REST API, MariaDB and API key set at boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pastefy-or-just-updated-pastebin-and-git)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the API key is generated at deploy time, the MariaDB that stores the pastes is included with a volume, and every write answers `401` until the generated key is sent. Pastefy is an open-source self-hosted pastebin, a GitHub Gist alternative: store text and code snippets, share them by link, and read or create them over a REST API.

This template runs two services: **pastefy** (the pastebin API and web page behind one public domain) and **mariadb** (MariaDB 11.8 with a volume mounted at `/var/lib/mysql`). Pastes, folders and users live in MariaDB, so they survive redeploys of either service.

**Locked from boot.** Stock Pastefy lets anyone create pastes, and the only way to get an API key is to sign in through an OAuth provider, so a fresh instance has no credential an agent can use. This template's image requires login to create a paste, and at every boot creates an administrator and an API key from the `PASTEFY_API_KEY` variable (40 generated alphanumerics) once the database tables exist. A write without the key, or with a wrong one, answers `401`. Reading a paste is open to anyone who has its link, and a new paste is unlisted by default.

**Using it.** Create, update and delete pastes with the REST API below. The web page serves reads; its OAuth sign-in button is not connected to anything, so creating pastes from the page is not available.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `pastefy` service)
- Private URL: `http://pastefy.railway.internal:8080`
- Credentials: the variable `PASTEFY_API_KEY` on the `pastefy` service (there is no username)
- Auth: send `Authorization: Bearer $PASTEFY_API_KEY` on every write; a write without it or with a wrong key answers `401`
- Health: `GET /api/v2/app/info` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mariadb | `mariadb:11.8@sha256:6422478cb8e159f080fb1d8ccf65101e26fe51385787fde7d16c3b165a331f15` | Database |
| pastefy | `ghcr.io/bon5co/pastefy-railway:7.2.6@sha256:99c7b927bd453398cb2921a4f6546eaeb88e7cebd90d67df5fac36cad99ff1e2` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MARIADB_PASSWORD` | mariadb | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |
| `PASTEFY_API_KEY` | pastefy | (secret) |
| `DATABASE_PASSWORD` | pastefy | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; export MARIADB_DATABASE=pastefy MARIADB_USER=pastefy; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/api/v2/app/info`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/pastefy-or-just-updated-pastebin-and-git)
