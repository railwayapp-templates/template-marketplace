# Deploy PG On Rails on Railway

"PG On Rails" | Self-hosted Supabase. Amazing developer experience.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pg-on-rails)

## About

PG On Rails is a passion project that combines two of my favourite things: Supabase and Railway! It is **local-first** and is a joy to build Supabase applications with. It is a monorepo with one directory per service, and is designed for the modern deployment pattern of **watch paths.**

My longterm vision is to make PG On Rails *the best strategy for bootstrapping, building and self-hosting Supabase.*

Please visit the official [GitHub repo](https://github.com/BenIsenstein/pgonrails) to view GIFs of the deployment process.

You can now deploy and setup PG On Rails completely **hands-free**! With a single shell command, accomplish every step from the manual setup in minutes without lifting a finger. Simply run the following command on a Linux, MacOS or WSL terminal:

bash &lt;(curl -fsSL https://raw.githubusercontent.com/BenIsenstein/pgonrails-cli/main/start.sh)

For the manual tutorial, continue reading!

To deploy this template, only 3 environment variables need to be configured. Please visit the Supabase self-hosting tool to generate a JWT secret and keys, and input them when prompted into the `Postgres` service.

You can use your deployment as a remote backend only, or you can practice truly local-first development by running your project on your machine. To do this, you'll need to eject the project and clone your newly forked GitHub repo.

Whether remote or local, you'll be able to use the Supabase Studio dashboard right away, by copying the `DASHBOARD_PASSWORD` variable from the Envoy service. Visit the public url for Envoy, and log in with user `pgonrails` and the password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Envoy | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /envoy) | Web service |
| Supabase Realtime | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /realtime) | Worker |
| PgBouncer | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /pgbouncer) | TCP service |
| Supabase Auth | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /auth) | Worker |
| imgproxy | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /imgproxy) | Worker |
| RustFS Bucket Init | `rustfs/rc` | Worker |
| Supabase Studio | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /studio) | Worker |
| Site | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /site) | Web service |
| Postgres Meta | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /meta) | Worker |
| Postgres | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /db) | Database |
| PostgREST | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /rest) | Worker |
| Supabase Storage | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /storage) | Worker |
| Edge Functions | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /functions) | Worker |
| RustFS | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /rustfs) | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DASHBOARD_PASSWORD` | Envoy | (secret) |
| `DASHBOARD_USERNAME` | Envoy | (secret) |
| `SUPABASE_SECRET_KEY` | Envoy | (secret) |
| `DB_USER` | Supabase Realtime | (secret) |
| `DB_PASSWORD` | Supabase Realtime | (secret) |
| `API_JWT_SECRET` | Supabase Realtime | (secret) |
| `SECRET_KEY_BASE` | Supabase Realtime | (secret) |
| `METRICS_JWT_SECRET` | Supabase Realtime | (secret) |
| `DB_USER` | PgBouncer | (secret) |
| `DB_PASSWORD` | PgBouncer | (secret) |
| `GOTRUE_SMTP_USER` | Supabase Auth | (secret) |
| `GOTRUE_JWT_SECRET` | Supabase Auth | (secret) |
| `GOTRUE_MAILER_TEMPLATES_PASSWORD_CHANGED_NOTIFICATION` | Supabase Auth | (secret) |
| `GOTRUE_SECURITY_UPDATE_PASSWORD_REQUIRE_REAUTHENTICATION` | Supabase Auth | (secret) |
| `AWS_SECRET_ACCESS_KEY` | imgproxy | (secret) |
| `S3_SECRET` | RustFS Bucket Init | (secret) |
| `AUTH_JWT_SECRET` | Supabase Studio | (secret) |
| `POSTGRES_PASSWORD` | Supabase Studio | (secret) |
| `VITE_UPDATE_PASSWORD_REQUIRE_REAUTHENTICATION` | Site | (secret) |
| `NEXT_PUBLIC_UPDATE_PASSWORD_REQUIRE_REAUTHENTICATION` | Site | (secret) |
| `PG_META_DB_USER` | Postgres Meta | (secret) |
| `PG_META_DB_PASSWORD` | Postgres Meta | (secret) |
| `JWT_SECRET` | Postgres | (secret) |
| `DB_AUTH_PASSWORD` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `DB_STORAGE_PASSWORD` | Postgres | (secret) |
| `DB_WEBHOOKS_PASSWORD` | Postgres | (secret) |
| `DB_PGBOUNCER_PASSWORD` | Postgres | (secret) |
| `DB_SUPERUSER_PASSWORD` | Postgres | (secret) |
| `DB_AUTHENTICATOR_PASSWORD` | Postgres | (secret) |
| `PGRST_JWT_SECRET` | PostgREST | (secret) |
| `PGRST_APP_SETTINGS_JWT_SECRET` | PostgREST | (secret) |
| `DB_SUPER_USER` | Supabase Storage | (secret) |
| `AUTH_JWT_SECRET` | Supabase Storage | (secret) |
| `PGRST_JWT_SECRET` | Supabase Storage | (secret) |
| `AWS_SECRET_ACCESS_KEY` | Supabase Storage | (secret) |
| `S3_PROTOCOL_ACCESS_KEY_SECRET` | Supabase Storage | (secret) |
| `JWT_SECRET` | Edge Functions | (secret) |
| `S3_SECRET` | RustFS | (secret) |
| `RUSTFS_SECRET_KEY` | RustFS | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Start command:** `/bin/sh -ec "rc alias set supa-rustfs http://$RUSTFS_HOST:$RUSTFS_PORT $S3_ID $S3_SECRET && rc mb --ignore-existing supa-rustfs/$STORAGE_S3_BUCKET"`
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/data`

**Category:** Starters · **Languages:** Shell, TypeScript, PLpgSQL, Dockerfile, CSS, HTML

[View on Railway →](https://railway.com/deploy/pg-on-rails)
