# Deploy Halo on Railway

Open-source website builder and blog CMS with themes, plugins and Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/halo-cms)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/halo-cms?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=halo-cms)

[Halo](https://github.com/halo-dev/halo) is an open-source website builder and content management system for blogs, documentation and business sites. This template deploys Halo Community Edition 2.27.4 with a private PostgreSQL database.

Give the Halo service **at least 1 GB of RAM**. With 0.5 GB you will see a setup notice. The first boot starts Halo privately, installs its initial theme and plugins, creates the owner and checks that setup is closed. It then starts the public site. Expect two startup banners in the logs.

Open `/console` on your Railway domain and sign in as `admin` with the generated `ADMIN_PASSWORD` in Variables. Change the password in Halo and add a recovery email. The password and `SITE_TITLE` only initialize a new site. Changing them in Railway will not update an existing account or site. English is selected during setup.

To use your own domain, connect it in Networking, update `HALO_EXTERNAL_URL` to the new HTTPS origin without a trailing slash and check the site address in Halo's settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.12-alpine` | Database |
| Halo | [two-workspaces/halo](https://github.com/two-workspaces/halo) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | halo | Database created on the first boot. |
| `DATABASE_URL` | Postgres | - | Connection string on the private network, for your own tools. |
| `POSTGRES_USER` | Postgres | (secret) | Private database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |
| `PORT` | Halo | 8090 | Web port. Keep this in sync with the public domain. |
| `SITE_TITLE` | Halo | My site | Initial site name, up to 80 characters. Change it in Halo after setup. |
| `ADMIN_PASSWORD` | Halo | (secret) | Initial password for admin. Change it in Halo after first sign-in. |
| `SPRING_R2DBC_URL` | Halo | - | Postgres on the private network. |
| `HALO_EXTERNAL_URL` | Halo | - | Public HTTPS URL without a trailing slash. |
| `SPRING_R2DBC_PASSWORD` | Halo | (secret) | Private database password. |
| `SPRING_R2DBC_USERNAME` | Halo | (secret) | Private database user. |

## Configuration

- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/actuator/health/readiness`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.halo2`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/halo-cms)
