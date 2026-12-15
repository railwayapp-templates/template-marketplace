# Deploy Dawarich on Railway

Self-hosted Google Timeline alternative: location history, maps, stats

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dawarich-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dawarich-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=dawarich)

[Dawarich](https://github.com/Freika/dawarich) is a self-hosted alternative to Google Timeline: it keeps your location history and shows it on a map, with trips, visited places, countries and cities, and yearly and monthly stats. Your phone sends points through OwnTracks, Overland or the Dawarich iOS and Android apps, and you can import years of history from Google Takeout, GPX, GeoJSON, KML and other formats. This template runs the official image, pinned to a release, with PostGIS and Redis, and creates your admin account on the first boot.

- **Yours from the first second.** Upstream's setup creates a demo admin with a published password on an empty database. Here your admin is created from `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD` before that step runs, so the demo account never exists, and public sign-up is off: you add people yourself.
- **Three services.** Dawarich (the web app with its background jobs in the same process), PostGIS (Postgres with the geospatial extension Dawarich needs) and Redis (the job queue and cache). Each keeps its data on a volume: imported files and exports, the database, and queued jobs all survive redeploys and upgrades.
- **Secrets generated.** The session secret, the three keys that encrypt two-factor secrets (so 2FA works out of the box), the admin password, and the PostGIS and Redis passwords are generated at deploy.
- **A clear page instead of a crash loop.** If a setting is missing, PostGIS or Redis refuses the password or doesn't answer, the database has no PostGIS, or the service has too little memory, the domain shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.12.2-alpine` | Database |
| PostGIS | `postgis/postgis:17-3.5-alpine` | Database |
| Dawarich | [two-workspaces/dawarich](https://github.com/two-workspaces/dawarich) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated at deploy. |
| `POSTGRES_DB` | PostGIS | dawarich | Database created on the first boot. |
| `DATABASE_URL` | PostGIS | - | Connection string on the private network, for your own tools. |
| `POSTGRES_USER` | PostGIS | (secret) | Database superuser (PostGIS needs one to enable the extension). |
| `POSTGRES_PASSWORD` | PostGIS | (secret) | Database password, generated at deploy. |
| `PORT` | Dawarich | 3000 | Port Dawarich listens on; leave it at 3000. |
| `REDIS_URL` | Dawarich | - | Redis for the job queue and cache; wired to the bundled Redis, leave as is. |
| `TIME_ZONE` | Dawarich | UTC | Default time zone of the instance (each user can pick their own in Settings), e.g. Europe/Berlin. |
| `ADMIN_EMAIL` | Dawarich | admin@example.com | Email you sign in with. The admin account is created from it on the first boot only, while the database has no account. |
| `DATABASE_HOST` | Dawarich | - | PostGIS host on the private network; wired to the bundled PostGIS, leave as is. |
| `DATABASE_NAME` | Dawarich | - | Database name; wired to the bundled PostGIS, leave as is. |
| `DATABASE_PORT` | Dawarich | 5432 | PostGIS port; leave as is. |
| `STORE_GEODATA` | Dawarich | true | Keep reverse-geocoding results (place names) once a geocoding provider is set up. |
| `ADMIN_PASSWORD` | Dawarich | (secret) | Password of the admin account (12+ characters), generated at deploy and used on the first boot only. |
| `SECRET_KEY_BASE` | Dawarich | (secret) | Signs sign-in sessions; generated at deploy. Changing it signs everyone out. |
| `APPLICATION_HOSTS` | Dawarich | - | Domains Dawarich answers on, comma-separated. The Railway domain is always allowed; add a custom domain here and redeploy. |
| `DATABASE_PASSWORD` | Dawarich | (secret) | Database password; wired to the bundled PostGIS, leave as is. |
| `DATABASE_USERNAME` | Dawarich | (secret) | Database user; wired to the bundled PostGIS, leave as is. |
| `APPLICATION_PROTOCOL` | Dawarich | https | https: Railway serves the app over TLS, so sign-in cookies are marked secure. |
| `OTP_ENCRYPTION_PRIMARY_KEY` | Dawarich | - | Encrypts two-factor secrets; generated at deploy. Never change it once 2FA is in use. |
| `OTP_ENCRYPTION_DETERMINISTIC_KEY` | Dawarich | - | Encrypts two-factor secrets; generated at deploy. Never change it once 2FA is in use. |
| `OTP_ENCRYPTION_KEY_DERIVATION_SALT` | Dawarich | - | Encrypts two-factor secrets; generated at deploy. Never change it once 2FA is in use. |

## Configuration

- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --dir /data --save 900 1 --save 300 10 --appendonly no --stop-writes-on-bgsave-error no'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Shell, Ruby, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/dawarich-server)
