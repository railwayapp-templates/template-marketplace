# Deploy Teable on Railway

Teable no-code database (official image), admin set at deploy, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/teable-3)

## About

Teable is an open-source, no-code database with a spreadsheet interface, an alternative to Airtable. You build tables with grid, form, kanban, gallery and calendar views, link records between tables, add formulas, lookups and rollups, and work on the same base with your team in real time. Everything is available through a REST API, and the data lives in PostgreSQL.

Teable is a single Node.js service that stores every table in PostgreSQL and uses Redis for cache, sessions and queues. It keeps attachments on disk, so it needs a volume. It also needs several secrets: if they aren't set, Teable starts with publicly known default keys and warns about it in the logs. On a fresh install, the first person to sign up becomes the instance admin, and anyone can sign up after that.

This template creates your admin account at deploy, turns off public sign-up, generates every secret, and runs Teable with PostgreSQL and Redis on Railway's private network.

It uses Teable's official image, which includes the paid features. **Paid features stay locked until you add a license**; tables, views, forms, collaboration and the API work without one. For the open-source build only, deploy the Teable Community template instead.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.12` | Database |
| teable | `ghcr.io/teableio/teable:release.2026-11-05T12-40-53Z.3790` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `PORT` | teable | 3000 | Port Teable listens on |
| `SECRET_KEY` | teable | (secret) | Signs logins and encrypts stored credentials (generated). Keep it; changing it logs everyone out |
| `SPACE_NAME` | teable | My Space | Name of the first space, created with the admin on first start |
| `ADMIN_EMAIL` | teable | - | Email of the admin account, created on first start. You log in with it |
| `PUBLIC_ORIGIN` | teable | - | Public URL of this service (auto-configured) |
| `ADMIN_PASSWORD` | teable | (secret) | Admin password (generated). Read it here after deploy |
| `TEABLE_SETUP_JS` | teable | const B = `http://127.0.0.1:${process.env.PORT || 3000}`;
const E = process.env.ADMIN_EMAIL, P = process.env.ADMIN_PASSWORD;
const log = (...a) => console.log('[owner-setup]', ...a);
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const call = async (method, path, body, cookie) => {
  const r = await fetch(B + path, { method, headers: { 'content-type': 'application/json', ...(cookie ? { cookie } : {}) }, body: body ? JSON.stringify(body) : undefined });
  return { status: r.status, text: await r.text(), cookie: r.headers.getSetCookie().map((c) => c.split(';')[0]).join('; ') };
};
(async () => {
  if (!E || !P) return log('ADMIN_EMAIL or ADMIN_PASSWORD is empty, skipping');
  let up = false;
  for (let i = 0; i < 450 && !up; i++) { try { up = (await fetch(B + '/health')).ok; } catch {} if (!up) await sleep(2000); }
  if (!up) return log('Teable did not start, skipping');
  const s = await call('POST', '/api/auth/signup', { email: E, password: P });
  if (s.status >= 300) return log('owner already exists, skipping:', s.status, s.text.slice(0, 120));
  log('owner created:', E);
  let cookie = s.cookie;
  if (!cookie) cookie = (await call('POST', '/api/auth/signin', { email: E, password: P })).cookie;
  const r = await call('PATCH', '/api/admin/setting', { disallowSignUp: true }, cookie);
  log('public sign-up turned off:', r.status === 200 ? 'ok' : `${r.status} ${r.text.slice(0, 120)}`);
  const sp = await call('POST', '/api/space', { name: process.env.SPACE_NAME || 'My Space' }, cookie);
  log('first space created:', sp.status === 201 || sp.status === 200 ? 'ok' : `${sp.status} ${sp.text.slice(0, 120)}`);
})(); | Creates the admin from ADMIN_EMAIL and a first space on first start, and turns off public sign-up. Runs from the start command |
| `SANDBOX_JWT_SECRET` | teable | (secret) | Signs tokens for the built-in automation script sandbox (generated) |
| `PRISMA_DATABASE_URL` | teable | - | Postgres over the private network (auto-configured) |
| `BACKEND_CACHE_PROVIDER` | teable | redis | Cache, sessions and queues in Redis |
| `BACKEND_CACHE_REDIS_URI` | teable | - | Redis over the private network (auto-configured) |
| `BACKEND_STORAGE_PROVIDER` | teable | local | Attachments are stored on the volume |
| `TELEMETRY_REPORT_DISABLED` | teable | true | Turn off Teable's self-hosted telemetry report |
| `BACKEND_MAIL_ENCRYPTION_IV` | teable | - | Encrypts email unsubscribe links (generated) |
| `NEXT_ENV_IMAGES_ALL_REMOTE` | teable | true | Let Teable show images from any URL |
| `BACKEND_MAIL_ENCRYPTION_KEY` | teable | - | Encrypts email unsubscribe links (generated) |
| `BACKEND_STORAGE_ENCRYPTION_IV` | teable | - | Encrypts attachment links (generated) |
| `BACKEND_STORAGE_ENCRYPTION_KEY` | teable | - | Encrypts attachment links (generated) |
| `BACKEND_DATA_DB_URL_ENCRYPTION_IV` | teable | - | Encrypts external database URLs (generated) |
| `BACKEND_ACCESS_TOKEN_ENCRYPTION_IV` | teable | (secret) | Encrypts personal access tokens (generated) |
| `BACKEND_DATA_DB_URL_ENCRYPTION_KEY` | teable | - | Encrypts external database URLs (generated) |
| `BACKEND_ACCESS_TOKEN_ENCRYPTION_KEY` | teable | (secret) | Encrypts personal access tokens (generated) |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "printenv TEABLE_SETUP_JS > /tmp/owner-setup.js; node /tmp/owner-setup.js & exec scripts/start.sh"`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.assets`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/teable-3)
