# Deploy Cron Sentinel: Healthchecks [Oct '26] on Railway

Pinned Healthchecks plus private Postgres. No required variables.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cron-sentinel-healthchecks-oct-26)

## About

Cron Sentinel is a self-hosted monitor for cron jobs and backups. A job pings a URL when it finishes. If the ping is late or fails, you get an alert.

It runs the [Healthchecks](https://github.com/healthchecks/healthchecks) image, pinned to v4.4, with PostgreSQL. This template is not affiliated with the Healthchecks project.

- Healthchecks listens on the public Railway domain. The database has no public port.
- PostgreSQL 18 keeps check history on a volume. `PGDATA` is a subdirectory of that volume, so the first boot can initialize the database.
- Signup is closed. The first boot creates one admin. The email is `admin@cron-sentinel.local` unless you change `ADMIN_EMAIL`. The password is the generated `ADMIN_PASSWORD` on the Healthchecks service.
- `SECRET_KEY` and `ADMIN_PASSWORD` are generated for each new deploy.
- Apprise is on, so Telegram, Discord, Slack, ntfy, and webhooks work without SMTP.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| healthchecks | `healthchecks/healthchecks:v4.4` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `DB` | healthchecks | postgres | Database engine. Leave as postgres. |
| `TZ` | healthchecks | Europe/Berlin | Timezone for check schedules. |
| `DEBUG` | healthchecks | False | Django debug mode. Keep False. |
| `DB_USER` | healthchecks | (secret) | - |
| `SITE_NAME` | healthchecks | Cron Sentinel | Name shown in the UI. |
| `DB_SSLMODE` | healthchecks | disable | SSL mode for the private database connection. |
| `SECRET_KEY` | healthchecks | (secret) | - |
| `ADMIN_EMAIL` | healthchecks | admin@cron-sentinel.local | Login email. The password is ADMIN_PASSWORD. |
| `DB_PASSWORD` | healthchecks | (secret) | - |
| `ALLOWED_HOSTS` | healthchecks | * | Django allowed hosts. Star also covers Railway healthchecks. |
| `ADMIN_PASSWORD` | healthchecks | (secret) | - |
| `APPRISE_ENABLED` | healthchecks | True | Enable Apprise notifications such as Telegram. |
| `UWSGI_PROCESSES` | healthchecks | 2 | uWSGI worker processes. |
| `REGISTRATION_OPEN` | healthchecks | False | Public signup. Keep False. |
| `DEFAULT_FROM_EMAIL` | healthchecks | alerts@cron-sentinel.local | From address when SMTP is configured. |
| `EMAIL_USE_VERIFICATION` | healthchecks | False | Require email verification before login. |
| `SECURE_PROXY_SSL_HEADER` | healthchecks | HTTP_X_FORWARDED_PROTO,https | Trust Railway's HTTPS proxy header. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `python -c "import base64,runpy,pathlib; pathlib.Path('/tmp/hc-run.py').write_bytes(base64.b64decode('aW1wb3J0IGJhc2U2NAppbXBvcnQgb3MKaW1wb3J0IHBhdGhsaWIKaW1wb3J0IHN1YnByb2Nlc3MKaW1wb3J0IHN5cwppbXBvcnQgdGltZQoKb3MuY2hkaXIoIi9vcHQvaGVhbHRoY2hlY2tzIikKCmZvciBfIGluIHJhbmdlKDMwKToKICAgIGlmIHN1YnByb2Nlc3MuY2FsbChbc3lzLmV4ZWN1dGFibGUsICJtYW5hZ2UucHkiLCAibWlncmF0ZSIsICItLW5vaW5wdXQiXSkgPT0gMDoKICAgICAgICBicmVhawogICAgdGltZS5zbGVlcCgyKQplbHNlOgogICAgc3lzLmV4aXQoImRhdGFiYXNlIGRpZCBub3QgYmVjb21lIHJlYWR5IikKCmJvb3QgPSByJycnCmltcG9ydCBvcwpmcm9tIGRqYW5nby5jb250cmliLmF1dGgubW9kZWxzIGltcG9ydCBVc2VyCmZyb20gaGMuYWNjb3VudHMubW9kZWxzIGltcG9ydCBQcm9maWxlLCBQcm9qZWN0CmZyb20gaGMuYXBpLm1vZGVscyBpbXBvcnQgQ2hlY2sKCmVtYWlsID0gb3MuZW52aXJvblsiQURNSU5fRU1BSUwiXS5zdHJpcCgpCnBhc3N3b3JkID0gb3MuZW52aXJvblsiQURNSU5fUEFTU1dPUkQiXQp0eiA9IG9zLmVudmlyb24uZ2V0KCJUWiIpIG9yICJVVEMiCnVzZXIgPSBVc2VyLm9iamVjdHMuZmlsdGVyKGVtYWlsX19pZXhhY3Q9ZW1haWwpLmZpcnN0KCkKaWYgdXNlciBpcyBOb25lOgogICAgdXNlciA9IFVzZXIodXNlcm5hbWU9ZW1haWxbOjE1MF0sIGVtYWlsPWVtYWlsLCBpc19zdGFmZj1UcnVlLCBpc19zdXBlcnVzZXI9VHJ1ZSkKICAgIHVzZXIuc2V0X3Bhc3N3b3JkKHBhc3N3b3JkKQogICAgdXNlci5zYXZlKCkKICAgIHByb2plY3QgPSBQcm9qZWN0KG93bmVyPXVzZXIsIG5hbWU9IkNyb24gam9icyIsIGJhZGdlX2tleT11c2VyLnVzZXJuYW1lKQogICAgcHJvamVjdC5zYXZlKCkKICAgIENoZWNrLm9iamVjdHMuY3JlYXRlKHByb2plY3Q9cHJvamVjdCwgbmFtZT0iTXkgRmlyc3QgQ2hlY2siLCBzbHVnPSJteS1maXJzdC1jaGVjayIpCnByb2ZpbGUgPSBQcm9maWxlLm9iamVjdHMuZm9yX3VzZXIodXNlcikKaWYgcHJvZmlsZS50eiAhPSB0ejoKICAgIHByb2ZpbGUudHogPSB0egogICAgcHJvZmlsZS5zYXZlKHVwZGF0ZV9maWVsZHM9WyJ0eiJdKQonJycKcGF0aGxpYi5QYXRoKCIvdG1wL2hjLWJvb3QucHkiKS53cml0ZV90ZXh0KGJvb3QpCnJjID0gc3VicHJvY2Vzcy5jYWxsKAogICAgWwogICAgICAgIHN5cy5leGVjdXRhYmxlLAogICAgICAgICJtYW5hZ2UucHkiLAogICAgICAgICJzaGVsbCIsCiAgICAgICAgIi1jIiwKICAgICAgICAiZXhlYyhvcGVuKCcvdG1wL2hjLWJvb3QucHknKS5yZWFkKCkpIiwKICAgIF0KKQppZiByYyAhPSAwOgogICAgc3lzLmV4aXQocmMpCgpwb3J0ID0gb3MuZW52aXJvbi5nZXQoIlBPUlQiKSBvciAiODAwMCIKcHJpbnQoZiJyYWlsd2F5LXBvcnQ9e3BvcnR9IiwgZmx1c2g9VHJ1ZSkKYXJncyA9IFsKICAgICJ1d3NnaSIsCiAgICAiLS1pbmkiLAogICAgIi9vcHQvaGVhbHRoY2hlY2tzL2RvY2tlci91d3NnaS5pbmkiLAogICAgIi0tbG9nLWZvcm1hdCIsCiAgICAiJShhZGRyKSAlKG1ldGhvZCkgJSh1cmkpIC0+ICUoc3RhdHVzKSIsCl0KaWYgcG9ydCAhPSAiODAwMCI6CiAgICBhcmdzLmV4dGVuZChbIi0taHR0cC1zb2NrZXQiLCBmIjp7cG9ydH0iXSkKb3MuZXhlY3ZwKCJ1d3NnaSIsIGFyZ3MpCg==')); runpy.run_path('/tmp/hc-run.py')"`
- **Healthcheck:** `/api/v3/status/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability

[View on Railway →](https://railway.com/deploy/cron-sentinel-healthchecks-oct-26)
