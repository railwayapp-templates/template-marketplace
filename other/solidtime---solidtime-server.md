# Deploy solidtime on Railway

solidtime open-source time tracker with worker, scheduler and Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/solidtime-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/solidtime-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=solidtime)

[solidtime](https://github.com/solidtime-io/solidtime) is a modern open-source time tracker for freelancers and agencies: a timer and timesheet, projects, clients, tasks and tags, billable rates per member or project, a team in organizations with roles, and reports you can share or export. This template runs the official image, pinned to a release, as a web service, a queue worker and a scheduler on its own Postgres, and creates your account on the first boot.

- **Yours from the first second.** The first account is created from `SOLIDTIME_ADMIN_EMAIL` and the generated `SOLIDTIME_ADMIN_PASSWORD` before the public port opens, and sign-up is invite-only: people get an account by accepting an invitation to your organization. Nobody can register on their own.
- **Four services, the way upstream runs it.** solidtime (the web app and API on Laravel Octane), a worker for the job queue (invitation emails, project time totals), a scheduler for the minute-by-minute housekeeping (running-timer reminders, expiring reports), and Postgres, which also carries the queue, cache and sessions. Uploads and exports sit on a volume, so everything survives redeploys and upgrades.
- **Secrets generated.** The Laravel key and the Postgres password are generated at deploy; the RSA key pair behind API tokens is made on the first boot and kept on the volume.
- **A clear page instead of a crash loop.** If a key or the first account's details are malformed, the database is unreachable, or a service has too little memory, the web service shows a page that says what to fix (the worker and scheduler say it in their logs).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| scheduler | [two-workspaces/solidtime](https://github.com/two-workspaces/solidtime) | Worker |
| solidtime | [two-workspaces/solidtime](https://github.com/two-workspaces/solidtime) | Web service |
| worker | [two-workspaces/solidtime](https://github.com/two-workspaces/solidtime) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | solidtime | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `APP_KEY` | scheduler | - | Same as the solidtime service; leave as is. |
| `APP_URL` | scheduler | - | Same as the solidtime service; leave as is. |
| `DB_HOST` | scheduler | - | Postgres host, wired to the bundled Postgres; leave as is. |
| `DB_PORT` | scheduler | - | Postgres port; leave as is. |
| `LOG_LEVEL` | scheduler | debug | Log level. debug is needed while MAIL_MAILER=log, since emails are logged at debug; info or warning once email is set up. |
| `MAIL_HOST` | scheduler | - | Follows the solidtime service; change it there and redeploy this one. |
| `MAIL_PORT` | scheduler | - | Follows the solidtime service; change it there and redeploy this one. |
| `DB_DATABASE` | scheduler | - | Postgres database; leave as is. |
| `DB_PASSWORD` | scheduler | (secret) | Postgres password; leave as is. |
| `DB_SSL_MODE` | scheduler | prefer | Postgres TLS mode; leave as is. |
| `DB_USERNAME` | scheduler | (secret) | Postgres user; leave as is. |
| `LOG_CHANNEL` | scheduler | stderr | Logs go to Railway's log view; leave as is. |
| `MAIL_MAILER` | scheduler | - | Follows the solidtime service; change it there and redeploy this one. |
| `CACHE_DRIVER` | scheduler | database | Cache shared by all three services through Postgres; leave as is. |
| `DB_CONNECTION` | scheduler | pgsql | Database driver; leave as is. |
| `MAIL_PASSWORD` | scheduler | (secret) | Follows the solidtime service; change it there and redeploy this one. |
| `MAIL_USERNAME` | scheduler | (secret) | Follows the solidtime service; change it there and redeploy this one. |
| `MAIL_FROM_NAME` | scheduler | - | Follows the solidtime service; change it there and redeploy this one. |
| `SESSION_DRIVER` | scheduler | database | Sessions kept in Postgres, so sign-ins survive redeploys; leave as is. |
| `SOLIDTIME_ROLE` | scheduler | scheduler | What this service runs: scheduler. Leave as is. |
| `APP_FORCE_HTTPS` | scheduler | true | Links and cookies use https (Railway terminates TLS); leave as is. |
| `FILESYSTEM_DISK` | scheduler | local | Private files (imports, exports) on the volume; leave as is. |
| `MAIL_ENCRYPTION` | scheduler | - | Follows the solidtime service; change it there and redeploy this one. |
| `TRUSTED_PROXIES` | scheduler | 0.0.0.0/0,::/0 | Trust Railway's edge for the client address and https; leave as is. |
| `QUEUE_CONNECTION` | scheduler | database | Jobs go through Postgres to the worker service; leave as is. |
| `MAIL_FROM_ADDRESS` | scheduler | - | Follows the solidtime service; change it there and redeploy this one. |
| `PUBLIC_FILESYSTEM_DISK` | scheduler | public | Public files (profile photos) on the volume; leave as is. |
| `SCHEDULING_TASK_SELF_HOSTING_TELEMETRY` | scheduler | false | Upstream's anonymous usage telemetry, off here. Set true to send it. |
| `PORT` | solidtime | 8000 | Port solidtime listens on; leave it at 8000. |
| `APP_KEY` | solidtime | - | Laravel encryption key (base64: + 32 bytes), generated. Never change it: sessions and encrypted data depend on it. |
| `APP_URL` | solidtime | - | Public address with https://. On a custom domain, set it to https://your.domain and redeploy all three solidtime services. |
| `DB_HOST` | solidtime | - | Postgres host, wired to the bundled Postgres; leave as is. |
| `DB_PORT` | solidtime | - | Postgres port; leave as is. |
| `LOG_LEVEL` | solidtime | debug | Log level. debug is needed while MAIL_MAILER=log, since emails are logged at debug; info or warning once email is set up. |
| `MAIL_HOST` | solidtime | - | SMTP host, used when MAIL_MAILER=smtp. |
| `MAIL_PORT` | solidtime | 587 | SMTP port. |
| `DB_DATABASE` | solidtime | - | Postgres database; leave as is. |
| `DB_PASSWORD` | solidtime | (secret) | Postgres password; leave as is. |
| `DB_SSL_MODE` | solidtime | prefer | Postgres TLS mode; leave as is. |
| `DB_USERNAME` | solidtime | (secret) | Postgres user; leave as is. |
| `LOG_CHANNEL` | solidtime | stderr | Logs go to Railway's log view; leave as is. |
| `MAIL_MAILER` | solidtime | log | log writes emails (invitations, password resets) to the service logs. Set smtp and the MAIL_* below to send them; Railway opens outbound SMTP on Pro only. |
| `CACHE_DRIVER` | solidtime | database | Cache shared by all three services through Postgres; leave as is. |
| `DB_CONNECTION` | solidtime | pgsql | Database driver; leave as is. |
| `MAIL_PASSWORD` | solidtime | (secret) | SMTP password. |
| `MAIL_USERNAME` | solidtime | (secret) | SMTP user. |
| `MAIL_FROM_NAME` | solidtime | solidtime | Sender name of solidtime's emails. |
| `SESSION_DRIVER` | solidtime | database | Sessions kept in Postgres, so sign-ins survive redeploys; leave as is. |
| `SOLIDTIME_ROLE` | solidtime | web | What this service runs: web. Leave as is. |
| `APP_FORCE_HTTPS` | solidtime | true | Links and cookies use https (Railway terminates TLS); leave as is. |
| `FILESYSTEM_DISK` | solidtime | local | Private files (imports, exports) on the volume; leave as is. |
| `MAIL_ENCRYPTION` | solidtime | tls | SMTP encryption: tls or ssl. |
| `TRUSTED_PROXIES` | solidtime | 0.0.0.0/0,::/0 | Trust Railway's edge for the client address and https; leave as is. |
| `QUEUE_CONNECTION` | solidtime | database | Jobs go through Postgres to the worker service; leave as is. |
| `MAIL_FROM_ADDRESS` | solidtime | - | Sender address of solidtime's emails. |
| `SOLIDTIME_ADMIN_NAME` | solidtime | Admin | Display name of the first account. |
| `SOLIDTIME_ADMIN_EMAIL` | solidtime | admin@example.com | Email (login) of the first account, created on the first boot only. It owns the first organization and gets the admin panel at /admin. |
| `SOLIDTIME_WEB_WORKERS` | solidtime | 2 | Octane request workers (each holds ~40 MB). Raise for a busy team. |
| `PUBLIC_FILESYSTEM_DISK` | solidtime | public | Public files (profile photos) on the volume; leave as is. |
| `APP_ENABLE_REGISTRATION` | solidtime | invite-only | Who can create an account: invite-only (people you invite to an organization), off (nobody) or on (anyone with the link). |
| `SOLIDTIME_ADMIN_PASSWORD` | solidtime | (secret) | Password of the first account (12+ characters), set on the first boot only: change it in your profile afterwards. |
| `SCHEDULING_TASK_SELF_HOSTING_TELEMETRY` | solidtime | false | Upstream's anonymous usage telemetry, off here. Set true to send it. |
| `APP_KEY` | worker | - | Same as the solidtime service; leave as is. |
| `APP_URL` | worker | - | Same as the solidtime service; leave as is. |
| `DB_HOST` | worker | - | Postgres host, wired to the bundled Postgres; leave as is. |
| `DB_PORT` | worker | - | Postgres port; leave as is. |
| `LOG_LEVEL` | worker | debug | Log level. debug is needed while MAIL_MAILER=log, since emails are logged at debug; info or warning once email is set up. |
| `MAIL_HOST` | worker | - | Follows the solidtime service; change it there and redeploy this one. |
| `MAIL_PORT` | worker | - | Follows the solidtime service; change it there and redeploy this one. |
| `DB_DATABASE` | worker | - | Postgres database; leave as is. |
| `DB_PASSWORD` | worker | (secret) | Postgres password; leave as is. |
| `DB_SSL_MODE` | worker | prefer | Postgres TLS mode; leave as is. |
| `DB_USERNAME` | worker | (secret) | Postgres user; leave as is. |
| `LOG_CHANNEL` | worker | stderr | Logs go to Railway's log view; leave as is. |
| `MAIL_MAILER` | worker | - | Follows the solidtime service; change it there and redeploy this one. |
| `CACHE_DRIVER` | worker | database | Cache shared by all three services through Postgres; leave as is. |
| `DB_CONNECTION` | worker | pgsql | Database driver; leave as is. |
| `MAIL_PASSWORD` | worker | (secret) | Follows the solidtime service; change it there and redeploy this one. |
| `MAIL_USERNAME` | worker | (secret) | Follows the solidtime service; change it there and redeploy this one. |
| `MAIL_FROM_NAME` | worker | - | Follows the solidtime service; change it there and redeploy this one. |
| `SESSION_DRIVER` | worker | database | Sessions kept in Postgres, so sign-ins survive redeploys; leave as is. |
| `SOLIDTIME_ROLE` | worker | worker | What this service runs: worker. Leave as is. |
| `APP_FORCE_HTTPS` | worker | true | Links and cookies use https (Railway terminates TLS); leave as is. |
| `FILESYSTEM_DISK` | worker | local | Private files (imports, exports) on the volume; leave as is. |
| `MAIL_ENCRYPTION` | worker | - | Follows the solidtime service; change it there and redeploy this one. |
| `TRUSTED_PROXIES` | worker | 0.0.0.0/0,::/0 | Trust Railway's edge for the client address and https; leave as is. |
| `QUEUE_CONNECTION` | worker | database | Jobs go through Postgres to the worker service; leave as is. |
| `MAIL_FROM_ADDRESS` | worker | - | Follows the solidtime service; change it there and redeploy this one. |
| `PUBLIC_FILESYSTEM_DISK` | worker | public | Public files (profile photos) on the volume; leave as is. |
| `SCHEDULING_TASK_SELF_HOSTING_TELEMETRY` | worker | false | Upstream's anonymous usage telemetry, off here. Set true to send it. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health-check/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage/app`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/solidtime-server)
