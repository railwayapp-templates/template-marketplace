# Deploy Fleet on Railway

Open device management: query and secure laptops and servers with osquery

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fleet-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fleet-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=fleet-server)

[Fleet](https://github.com/fleetdm/fleet) is open-source device management built on osquery. It shows what runs on your Macs, Windows PCs and Linux servers, answers live SQL queries across them and checks installed software for known vulnerabilities. This template runs Fleet 5.0.0 with private MySQL 8.4 and Redis services.

Open the Railway domain and sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD` from the Fleet service's Variables tab. Set your email before deploying. It defaults to `admin@example.com`. The template creates this admin on a private address before the public port opens, so nobody can claim the setup page. Change the password in Fleet after you sign in. Editing the variables later doesn't change an existing account.

To enroll a device, open **Hosts → Add hosts** in Fleet. The dialog builds a fleetd installer or shows an osquery command with your enroll secret and your Railway address. Agents connect over HTTPS through Railway's edge. No extra ports are needed. `SERVER_URL` sets the initial address. If you connect a custom domain in Networking, update **Settings → Organization settings → Fleet web address** before enrolling devices.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8.4.13` | Database |
| Redis | `redis:8.12.2-alpine` | Database |
| Fleet | [two-workspaces/fleet](https://github.com/two-workspaces/fleet) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQL_USER` | MySQL | (secret) | Application database user. |
| `MYSQL_DATABASE` | MySQL | fleet | Database created on the first boot. |
| `MYSQL_PASSWORD` | MySQL | (secret) | Application database password, generated at deploy. |
| `MALLOC_ARENA_MAX` | MySQL | 2 | Fewer allocator arenas keep MySQL's memory low. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Database administrator password, generated at deploy. |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated at deploy. |
| `PORT` | Fleet | 8080 | Web port. Keep this in sync with the public domain. |
| `ORG_NAME` | Fleet | My organization | Initial organization name shown in Fleet. Change it later in Settings. |
| `SERVER_URL` | Fleet | - | Initial Fleet web address that agents enroll through. HTTPS, no trailing slash. |
| `ADMIN_EMAIL` | Fleet | admin@example.com | Email the first admin signs in with. Set before the first deployment. |
| `ADMIN_PASSWORD` | Fleet | (secret) | Initial admin password. Change it in Fleet after the first sign-in. |
| `FLEET_MYSQL_ADDRESS` | Fleet | - | Private MySQL host and port. |
| `FLEET_REDIS_ADDRESS` | Fleet | - | Private Redis host and port. |
| `FLEET_MYSQL_DATABASE` | Fleet | - | MySQL database. |
| `FLEET_MYSQL_PASSWORD` | Fleet | (secret) | MySQL password. |
| `FLEET_MYSQL_USERNAME` | Fleet | (secret) | MySQL user. |
| `FLEET_REDIS_PASSWORD` | Fleet | (secret) | Redis password. |
| `FLEET_SERVER_PRIVATE_KEY` | Fleet | - | Encrypts stored secrets. Never change it after the first deployment. |

## Configuration

- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; bp=$((m / 1048576 / 8)); [ $bp -gt 256 ] && bp=256; [ $bp -lt 64 ] && bp=64; exec docker-entrypoint.sh mysqld --datadir=/var/lib/mysql/data --skip-log-bin --performance-schema=OFF --mysqlx=OFF --skip-name-resolve --innodb-buffer-pool-size=${bp}M --innodb-log-buffer-size=16M --max-connections=60 --temptable-max-ram=64M --table-open-cache=400 --table-definition-cache=600'`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --dir /data --save 900 1 --save 300 10 --appendonly no --stop-writes-on-bgsave-error no'`
- **Volume:** `/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/fleet-server)
