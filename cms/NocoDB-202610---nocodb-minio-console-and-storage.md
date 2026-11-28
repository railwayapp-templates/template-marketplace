# Deploy NocoDB 2026.10 on Railway

Airtable alternative: NocoDB with Postgres and a Railway Bucket

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nocodb-minio-console-and-storage)

## About

NocoDB is an open-source Airtable alternative: it turns a database into a collaborative spreadsheet with grid, kanban, gallery and form views, automations and a REST API. This template runs the official NocoDB image (2026.10.2) with PostgreSQL and a Railway Bucket for file attachments.

The template deploys NocoDB, a private PostgreSQL database and a Railway Bucket. NocoDB is the only public service and requires a login. The super admin is created at deploy from `NC_ADMIN_EMAIL` and a generated `NC_ADMIN_PASSWORD`, and sign-up is switched to invite-only right after, so nobody else can claim the instance. Uploads go through NocoDB into the private bucket, and browsers get signed links that expire, so attachments survive redeploys without a volume. Postgres has no public domain or TCP proxy. The NocoDB version is pinned and the stack was tested end to end: logins, refused strangers, tables, attachments and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NocoDB | `nocodb/nocodb:2026.10.2` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | NocoDB | 8080 | Port NocoDB listens on |
| `NC_DB` | NocoDB | - | Metadata database (private Postgres) |
| `NC_SETUP_JS` | NocoDB | // Closes open sign-up once the admin exists: logs in as NC_ADMIN_EMAIL and sets invite_only_signup.
const base = 'http://127.0.0.1:' + (process.env.PORT || 8080);
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
(async () => {
  for (let i = 0; i < 180; i++) {
    try { const r = await fetch(base + '/api/v1/health'); if (r.ok) break; } catch (e) {}
    await sleep(2000);
  }
  try {
    const s = await fetch(base + '/api/v1/auth/user/signin', { method: 'POST', headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ email: process.env.NC_ADMIN_EMAIL, password: process.env.NC_ADMIN_PASSWORD }) });
    if (!s.ok) { console.log('nocodb-setup: admin sign-in failed (' + s.status + '), invite-only not changed'); return; }
    const { token } = await s.json();
    const h = { 'content-type': 'application/json', 'xc-auth': token };
    const cur = await (await fetch(base + '/api/v1/app-settings', { headers: h })).json();
    if (cur.invite_only_signup) { console.log('nocodb-setup: sign-up already invite-only'); return; }
    const u = await fetch(base + '/api/v1/app-settings', { method: 'POST', headers: h, body: JSON.stringify({ ...cur, invite_only_signup: true }) });
    console.log('nocodb-setup: invite-only sign-up ' + (u.ok ? 'enabled' : 'NOT enabled (' + u.status + ')'));
  } catch (e) { console.log('nocodb-setup: ' + e.message); }
})();
 | Start-up script that switches sign-up to invite-only after the admin exists. Leave as is |
| `NC_S3_REGION` | NocoDB | - | Attachments: bucket region |
| `NC_PUBLIC_URL` | NocoDB | - | Public URL, used in emails and links |
| `NC_ADMIN_EMAIL` | NocoDB | admin@example.com | Email of the super admin created on first start. Change it before deploying; changing it later has no effect |
| `NC_S3_ENDPOINT` | NocoDB | - | Attachments: Railway Bucket endpoint |
| `NC_DISABLE_TELE` | NocoDB | true | Turn off NocoDB telemetry |
| `NC_S3_ACCESS_KEY` | NocoDB | - | Attachments: bucket access key |
| `NC_ADMIN_PASSWORD` | NocoDB | (secret) | Password of the super admin, generated. Read it in this variable after deploy |
| `NC_S3_BUCKET_NAME` | NocoDB | - | Attachments: Railway Bucket name |
| `NC_AUTH_JWT_SECRET` | NocoDB | (secret) | Signs login tokens. Generated |
| `NC_S3_ACCESS_SECRET` | NocoDB | (secret) | Attachments: bucket secret key |
| `NC_S3_FORCE_PATH_STYLE` | NocoDB | true | Path-style S3 URLs |
| `NC_ATTACHMENT_EXPIRE_SECONDS` | NocoDB | 7200 | How long signed attachment links stay valid (seconds) |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `/bin/sh -c 'printf %s "$NC_SETUP_JS" > /tmp/nc-setup.mjs; node /tmp/nc-setup.mjs & exec /usr/bin/dumb-init -- /usr/src/appEntry/start.sh'`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/nocodb-minio-console-and-storage)
