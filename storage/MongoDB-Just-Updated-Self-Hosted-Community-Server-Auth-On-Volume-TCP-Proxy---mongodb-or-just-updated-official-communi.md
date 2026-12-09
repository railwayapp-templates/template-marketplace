# Deploy MongoDB | (Just Updated) Self-Hosted Community Server, Auth On, Volume, TCP Proxy on Railway

MongoDB self-hosted Community Server, auth on, data on a volume, TCP proxy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mongodb-or-just-updated-official-communi)

## About

MongoDB is the document database behind a large share of Node.js, Python and Go back ends. This template runs a self-hosted MongoDB Community Server on the 9.0 release line (the official `mongodb/mongodb-community-server` image) as a single service, with the database port on a Railway TCP proxy and a Railway volume holding the data files.

- **Authentication is on from the first connection.** A root user named `admin` is created at first boot with a password generated per deploy. Anonymous clients are refused with `requires authentication`.
- **Your data survives redeploys.** The data directory `/data/db` is a Railway volume. The start command runs the server as root so the root-owned volume is writable, and prints the user id and mount owner in the deploy log so you can confirm it.
- **Rolling inside the 9.0 line.** The image tag is `9.0-ubi9-slim`, which follows every 9.0 patch release and never jumps to a new major version, so a redeploy picks up fixes without changing the on-disk format.
- **Cache size follows your plan.** The WiredTiger cache is set from the container's memory limit (half of it), not from the host's RAM, so the server does not size itself for a machine it cannot use.
- **Two ways in.** Services in the same project use the private URL; clients elsewhere use the TCP proxy URL.

### Agent contract

- Public URL: `MONGO_PUBLIC_URL` (the TCP proxy: `RAILWAY_TCP_PROXY_DOMAIN` and `RAILWAY_TCP_PROXY_PORT`, with the credentials in the URL)
- Private URL: `MONGO_PRIVATE_URL` (`mongodb://admin:PASSWORD@mongodb.railway.internal:27017/?authSource=admin`)
- Credentials: `MONGO_PASSWORD`, the password of the `admin` user (`authSource=admin`).
- Auth: SCRAM, with the user and password in the connection string userinfo, as in `MONGO_PUBLIC_URL`; a client that sends none can connect and ping but every data command answers `requires authentication`.
- Health: `db.runCommand({ping:1}).ok` returns `1` over `mongosh` (the service has no HTTP port, so no HTTP healthcheck).

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mongodb | `mongodb/mongodb-community-server:9.0-ubi9-slim` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MONGO_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then CM=$((M / 2 / 1048576)); [ "$CM" -lt 256 ] && CM=256; C=$(printf "%d.%02d" $((CM / 1024)) $(((CM % 1024) * 100 / 1024))); else C=0.50; fi; export MONGODB_INITDB_ROOT_USERNAME=admin MONGODB_INITDB_ROOT_PASSWORD="$MONGO_PASSWORD"; echo "[railway] uid=$(id -u) wiredTigerCacheGB=$C owner=$(stat -c %u:%g /data/db)"; exec /usr/local/bin/docker-entrypoint mongod --wiredTigerCacheSizeGB "$C"'`
- **TCP Proxies:** 27017
- **Volume:** `/data/db`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/mongodb-or-just-updated-official-communi)
