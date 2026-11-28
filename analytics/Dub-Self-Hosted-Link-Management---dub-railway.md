# Deploy Dub: Self-Hosted Link Management on Railway

Self-host Dub link management, analytics, and QR codes

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dub-railway)

## About

Dub is an open-source link management and attribution platform: branded short links on your own domains, QR codes, click and conversion tracking, and affiliate programs through Dub Partners. It is a developer-friendly, self-hostable alternative to Bitly, built on Next.js. This template runs it on Railway with its own MySQL database.

Dub reaches its database two ways at once, Prisma over the MySQL wire protocol and the PlanetScale serverless HTTP driver, so self-hosting it needs a MySQL database plus a PlanetScale-compatible HTTP proxy in front of it. This template provisions all three services and wires them together: private networking, the database connection, the generated application domain, and fresh NextAuth, encryption and cron secrets. The Prisma schema is synced during deployment, so there is no manual migration step. You supply credentials for the external services Dub uses for caching, queues, analytics and file storage.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Dub | [acewebs/dub-railway](https://github.com/acewebs/dub-railway) | Web service |
| MySQL | `mysql:9.4` | Database |
| PlanetScale Proxy | [acewebs/dub-railway](https://github.com/acewebs/dub-railway) (root: /railway/ps-http-sim) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `QSTASH_URL` | Dub | https://qstash.upstash.io | Upstash QStash endpoint. Change only if Upstash gives you a different region host. |
| `CRON_SECRET` | Dub | (secret) | Shared secret authenticating calls to Dub's /api/cron endpoints. Generated for you. |
| `DATABASE_URL` | Dub | - | Private MySQL connection string, used at runtime. Wired automatically. |
| `NEXTAUTH_URL` | Dub | - | Base URL NextAuth builds its callbacks from. Follows NEXT_PUBLIC_APP_DOMAIN. |
| `QSTASH_TOKEN` | Dub | (secret) | Upstash QStash token, from the QStash page at console.upstash.com. Background jobs do not run without it. |
| `ENCRYPTION_KEY` | Dub | - | Key encrypting stored integration tokens. Must base64-decode to exactly 32 bytes. |
| `NEXTAUTH_SECRET` | Dub | (secret) | Signing key for session cookies. Generated for you. |
| `GITHUB_CLIENT_ID` | Dub | - | GitHub OAuth app client ID. Its callback URL is https://<your-domain>/api/auth/callback/github, so create the app after the first deploy. |
| `STORAGE_BASE_URL` | Dub | - | Public URL the public bucket is served on, for example https://pub-xxxx.r2.dev. |
| `STORAGE_ENDPOINT` | Dub | - | S3-compatible endpoint, for example https://<account-id>.r2.cloudflarestorage.com. |
| `TINYBIRD_API_KEY` | Dub | (secret) | Tinybird workspace admin token. Click analytics records nothing without it. |
| `TINYBIRD_API_URL` | Dub | https://api.tinybird.co | Tinybird region host for your workspace. |
| `STRIPE_SECRET_KEY` | Dub | (secret) | Placeholder so the Stripe client loads at build. Replace it only to enable billing. |
| `GITHUB_CLIENT_SECRET` | Dub | (secret) | GitHub OAuth app client secret. Use GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET, or RESEND_API_KEY, for the other login methods. |
| `STORAGE_ACCESS_KEY_ID` | Dub | - | Access key ID for the object storage buckets. |
| `STORAGE_PUBLIC_BUCKET` | Dub | - | Name of the publicly readable bucket, holding logos and social cards. |
| `STRIPE_APP_SECRET_KEY` | Dub | (secret) | Placeholder for the Stripe app client. Replace it only to enable billing. |
| `NEXT_PUBLIC_APP_DOMAIN` | Dub | - | Hostname the dashboard is served on. Change it after adding your own domain to this service. |
| `STORAGE_PRIVATE_BUCKET` | Dub | - | Name of the private bucket. |
| `UPSTASH_REDIS_REST_URL` | Dub | - | Upstash Redis REST URL, from your database's REST API section at console.upstash.com. Caches links on the redirect path. |
| `QSTASH_NEXT_SIGNING_KEY` | Dub | - | QStash next signing key, used while rotating the signing key. |
| `UPSTASH_VECTOR_REST_URL` | Dub | https://dummy-vector.upstash.io | Placeholder so the Upstash Vector client loads at build. Replace it only to enable Dub's AI features. |
| `PLANETSCALE_DATABASE_URL` | Dub | - | Private address of the PlanetScale-compatible proxy that Dub's serverless driver queries. Wired automatically. |
| `UPSTASH_REDIS_REST_TOKEN` | Dub | (secret) | Upstash Redis REST token, from the same REST API section. |
| `STORAGE_SECRET_ACCESS_KEY` | Dub | (secret) | Secret access key for the object storage buckets. |
| `UPSTASH_VECTOR_REST_TOKEN` | Dub | (secret) | Placeholder token for Upstash Vector. |
| `QSTASH_CURRENT_SIGNING_KEY` | Dub | - | QStash current signing key, which verifies incoming job callbacks. |
| `STRIPE_APP_SECRET_KEY_TEST` | Dub | (secret) | Placeholder for the Stripe app's test mode. |
| `STRIPE_APP_SECRET_KEY_SANDBOX` | Dub | (secret) | Placeholder for the Stripe app's sandbox mode. |
| `MYSQLHOST` | MySQL | - | Railway private domain name. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | Private connection string, which Dub uses at runtime. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for the Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used for the Data panel. |
| `MYSQL_DATABASE` | MySQL | railway | Database to be created on image startup. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for the MySQL database. Generated per deployment. |
| `MYSQLHOST` | PlanetScale Proxy | - | Private hostname of the MySQL service this proxy forwards to. |
| `MYSQLPORT` | PlanetScale Proxy | - | Port of the MySQL service this proxy forwards to. |
| `MYSQLDATABASE` | PlanetScale Proxy | - | Database this proxy opens connections against. Credentials come from each incoming request, not from here. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **TCP Proxies:** 3306
- **Volume:** `/var/lib/mysql`

**Category:** Analytics · **Languages:** TypeScript, JavaScript, Dockerfile, CSS, Shell, HTML

[View on Railway →](https://railway.com/deploy/dub-railway)
