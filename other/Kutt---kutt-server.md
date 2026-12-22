# Deploy Kutt on Railway

URL shortener with custom links, click stats and per-link passwords.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kutt-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kutt-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=kutt-server)

[Kutt](https://github.com/thedevs-network/kutt) is a self-hosted URL shortener with custom addresses, expiring links, password protection and click statistics. This template runs Kutt v3.2.7 and PostgreSQL on Railway.

Open the Railway domain and sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD` on Kutt's Variables tab. Set your email before deploying. It defaults to `admin@example.com`. The template creates the owner before it accepts traffic and only when the user table is empty. Change the password in Settings after setup. Editing the variables later won't reset an existing account.

Visitors can follow your short links. Registration and anonymous link creation are disabled. Keep them disabled to control who can use your domain. Login rate limits are on. Email and password recovery require a separate mail configuration.

For branded links, add a domain in Railway Networking and set `DEFAULT_DOMAIN` to the hostname alone. Keep the old domain connected while people still use those links. For scripts, generate an API key in Settings and send it as `X-API-Key` to `/api/v2/links`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kutt | [two-workspaces/kutt](https://github.com/two-workspaces/kutt) | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Kutt | 3000 | Web port. Keep this in sync with the public domain. |
| `DB_HOST` | Kutt | - | Private Postgres host. |
| `DB_NAME` | Kutt | - | Postgres database. |
| `DB_USER` | Kutt | (secret) | Postgres user. |
| `JWT_SECRET` | Kutt | (secret) | Signs login cookies. Changing it ends existing sessions. |
| `ADMIN_EMAIL` | Kutt | admin@example.com | Initial owner email. Set before the first deployment. |
| `DB_PASSWORD` | Kutt | (secret) | Generated Postgres password. |
| `ADMIN_PASSWORD` | Kutt | (secret) | Initial password, 12 to 64 characters. Change it in Settings after setup. |
| `DEFAULT_DOMAIN` | Kutt | - | Short link hostname without https:// or a path. |
| `POSTGRES_DB` | Postgres | kutt | Database created on the first boot. |
| `DATABASE_URL` | Postgres | - | Connection string on the private network, for your own tools. |
| `POSTGRES_USER` | Postgres | (secret) | Private database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/kutt/custom`
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/kutt-server)
