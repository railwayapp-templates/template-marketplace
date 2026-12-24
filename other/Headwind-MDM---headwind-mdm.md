# Deploy Headwind MDM on Railway

Open-source Android MDM: enrol, configure and lock down phones and tablets

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/headwind-mdm)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/headwind-mdm?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=headwind-mdm)

[Headwind MDM](https://github.com/h-mdm/hmdm-server) is an open-source mobile device management (MDM) server for Android phones and tablets. You enrol a device by scanning a QR code, then decide from a web panel which apps it has, what the home screen shows, whether it is locked to one app, and which settings its user may change. This template runs the community edition on the project's official image with Postgres, and replaces the default admin password before the server is reachable.

- **No admin / admin.** Headwind MDM creates the account `admin` with the password `admin` on a new database. Here the first start happens on an internal address only: the password becomes the generated `ADMIN_PASSWORD`, and only then does the server answer on your domain.
- **Published sample values replaced.** The sample configurations ship with a device password (`12345678`), two enrolment QR keys and a device number (`h0001`) that are the same on every install. Each gets a random value of its own.
- **Push over HTTPS.** Railway's domains carry HTTP, not MQTT, so the sample configurations use Headwind's "HTTP polling" push mode: a changed configuration reaches a waiting device in under a second, with no extra port.
- **Two services with their data on volumes.** Headwind MDM (your uploaded apps, icons and files) and Postgres. The Android agent is served from your own server.
- **A clear page instead of a crash loop.** If a setting is missing, Postgres refuses the password or there is no volume, the domain shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Headwind MDM | [two-workspaces/headwind-mdm](https://github.com/two-workspaces/headwind-mdm) | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Headwind MDM | 8080 | Port Headwind MDM listens on; leave it at 8080. |
| `SQL_BASE` | Headwind MDM | - | Database name; wired to the bundled Postgres, leave as is. |
| `SQL_HOST` | Headwind MDM | - | Postgres host on the private network; wired to the bundled Postgres, leave as is. |
| `SQL_PASS` | Headwind MDM | - | Database password; wired to the bundled Postgres, leave as is. |
| `SQL_PORT` | Headwind MDM | 5432 | Postgres port; leave as is. |
| `SQL_USER` | Headwind MDM | (secret) | Database user; wired to the bundled Postgres, leave as is. |
| `JWT_SECRET` | Headwind MDM | (secret) | Signs API sign-ins; generated at deploy. Changing it signs API clients out. |
| `ADMIN_EMAIL` | Headwind MDM | admin@example.com | Email of the admin account, used on the first boot; Headwind MDM sends password resets there once SMTP is set. |
| `BASE_DOMAIN` | Headwind MDM | - | Address your devices use, without https://. Set a custom domain here before you enrol the first device. |
| `ADMIN_PASSWORD` | Headwind MDM | (secret) | Password of the account admin (12+ characters), generated at deploy. Change it here and redeploy to reset a lost password. |
| `ALLOW_DEVICE_UPLOADS` | Headwind MDM | false | Lets devices upload apps to the server. Such uploads are signed only with a published secret, so leave it false unless you need it. |
| `POSTGRES_DB` | Postgres | hmdm | Database created on the first boot. |
| `DATABASE_URL` | Postgres | - | Connection string on the private network, for your own tools. |
| `POSTGRES_USER` | Postgres | (secret) | Database user created on the first boot. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |

## Configuration

- **Healthcheck:** `/rest/public/name`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Shell, Dockerfile, Java

[View on Railway →](https://railway.com/deploy/headwind-mdm)
