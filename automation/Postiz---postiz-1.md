# Deploy Postiz on Railway

Open-source social media scheduler with Temporal, Postgres and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postiz-1)

## About

Postiz is an open-source social media scheduler, an alternative to Buffer and Hootsuite. Write a post once, schedule it for X, LinkedIn, Bluesky, Mastodon, Instagram, Facebook, TikTok, YouTube, Reddit, Threads, Pinterest, Discord, Telegram and 20+ more channels, and see it on a shared calendar with your team. It includes an AI writing assistant, a media library, analytics and a public API.

Postiz runs a web app, an API and a background worker in one container. Scheduled posts are run by Temporal, a workflow engine with its own database; Postiz itself needs PostgreSQL and Redis, and a volume for uploaded media. On a fresh install anyone who opens the site can register and take over the instance, and Temporal's default setup adds sample search attributes that leave no room for the two Postiz needs, so the API fails to start.

This template runs the whole stack on Railway's private network: Postiz with the admin account created at deploy and public sign-up off, Temporal with its own PostgreSQL, PostgreSQL and Redis for Postiz, all on volumes, with pinned, tested versions.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Temporal DB | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Temporal | `temporalio/auto-setup:1.29.7` | Worker |
| Postiz | `ghcr.io/gitroomhq/postiz-app:v2.26.1` | Web service |
| Redis | `redis:8.12` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Temporal DB | temporal | Database name (Temporal creates temporal and temporal_visibility itself) |
| `DATABASE_URL` | Temporal DB | - | Private connection string |
| `POSTGRES_USER` | Temporal DB | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Temporal DB | (secret) | Database password (generated) |
| `DB` | Temporal | postgres12 | Temporal persistence driver |
| `DB_PORT` | Temporal | 5432 | Temporal DB port |
| `ENABLE_ES` | Temporal | false | Workflow search uses Postgres, so no Elasticsearch is needed |
| `BIND_ON_IP` | Temporal | 0.0.0.0 | Listen on the private network |
| `POSTGRES_PWD` | Temporal | - | Temporal DB password |
| `POSTGRES_USER` | Temporal | (secret) | Temporal DB user |
| `POSTGRES_SEEDS` | Temporal | - | Temporal DB private host |
| `TEMPORAL_ADDRESS` | Temporal | 127.0.0.1:7233 | Used by the setup scripts inside the container |
| `DEFAULT_NAMESPACE` | Temporal | default | Namespace Postiz uses |
| `TEMPORAL_BROADCAST_ADDRESS` | Temporal | 127.0.0.1 | Single-node cluster address |
| `SKIP_DEFAULT_NAMESPACE_CREATION` | Temporal | false | Create the default namespace on first start |
| `SKIP_ADD_CUSTOM_SEARCH_ATTRIBUTES` | Temporal | true | Don't add Temporal's sample search attributes: Postgres allows only 3 text attributes, and Postiz needs 2 of them |
| `PORT` | Postiz | 3000 | Port of the Postiz API inside the container; the healthcheck uses it. The public domain points to nginx on 5000 |
| `MAIN_URL` | Postiz | - | Public URL. Change it when you add a custom domain |
| `RUN_CRON` | Postiz | true | Run the background schedules in this instance |
| `REDIS_URL` | Postiz | - | Redis connection (private network) |
| `IS_GENERAL` | Postiz | true | Run as Postiz (not the legacy Gitroom mode) |
| `JWT_SECRET` | Postiz | (secret) | Signs logins (generated). Changing it logs everyone out |
| `NOT_SECURED` | Postiz | true | Lets the browser keep the login on a *.up.railway.app domain (Postiz's own login cookie is scoped to railway.app, which browsers reject). Delete this variable after you switch to a custom domain to get httpOnly login cookies |
| `DATABASE_URL` | Postiz | - | Postgres connection (private network) |
| `FRONTEND_URL` | Postiz | - | Public URL of the web app. Change it when you add a custom domain |
| `NX_ADD_PLUGINS` | Postiz | false | Build setting from upstream |
| `POSTIZ_SETUP_SH` | Postiz | #!/bin/sh
# Postiz on Railway: creates the admin account on first start, so the first
# visitor can't claim the instance. Runs next to Postiz and exits when done.
if [ -z "$POSTIZ_ADMIN_EMAIL" ] || [ -z "$POSTIZ_ADMIN_PASSWORD" ]; then
  echo "admin-setup: POSTIZ_ADMIN_EMAIL or POSTIZ_ADMIN_PASSWORD is empty; skipped"
  exit 0
fi
exec node -e '
const api = "http://127.0.0.1:" + (process.env.PORT || 3000);
const log = (m) => console.log("admin-setup: " + m);
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
(async () => {
  for (let i = 0; i < 300; i++) {
    let res;
    try { res = await fetch(api + "/auth/can-register"); } catch { await sleep(3000); continue; }
    if (!res.ok) { await sleep(3000); continue; }
    if (!(await res.json()).register) { log("an account already exists; skipped"); return; }
    const r = await fetch(api + "/auth/register", {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({
        provider: "LOCAL",
        email: process.env.POSTIZ_ADMIN_EMAIL,
        password: process.env.POSTIZ_ADMIN_PASSWORD,
        company: process.env.POSTIZ_ADMIN_COMPANY || "My Company",
      }),
    });
    const body = await r.text();
    if (r.ok) { log("admin " + process.env.POSTIZ_ADMIN_EMAIL + " created; log in with POSTIZ_ADMIN_PASSWORD"); return; }
    if (/already exists/i.test(body)) { log("admin " + process.env.POSTIZ_ADMIN_EMAIL + " already exists; skipped"); return; }
    log("register failed (" + r.status + "): " + body.slice(0, 200) + "; retrying");
    await sleep(5000);
  }
  log("backend did not come up in 15 minutes; admin not created");
})();
'
 | Creates the admin account from POSTIZ_ADMIN_EMAIL and POSTIZ_ADMIN_PASSWORD on first start |
| `STORAGE_PROVIDER` | Postiz | local | Where uploaded media is stored: local (the volume) or cloudflare (R2) |
| `TEMPORAL_ADDRESS` | Postiz | - | Temporal server (private network); runs scheduled posts |
| `UPLOAD_DIRECTORY` | Postiz | /uploads | Upload directory on the volume |
| `POSTIZ_ADMIN_EMAIL` | Postiz | - | Email of the admin account, created on first start. You log in with it |
| `BACKEND_INTERNAL_URL` | Postiz | http://localhost:3000 | API address inside the container |
| `DISABLE_REGISTRATION` | Postiz | true | Keep public sign-up off. Set to false for a while to let invited teammates create accounts |
| `POSTIZ_ADMIN_COMPANY` | Postiz | My Company | Name of the admin's workspace (organization) |
| `POSTIZ_ADMIN_PASSWORD` | Postiz | (secret) | Password of the admin account (generated). Read it here after deploy; applied only when the admin is created |
| `NEXT_PUBLIC_BACKEND_URL` | Postiz | - | Public URL of the API (served under /api) |
| `NEXT_PUBLIC_UPLOAD_DIRECTORY` | Postiz | /uploads | Public path of uploads |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `POSTGRES_DB` | Postgres | postiz | Database name (Postiz data) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf /uploads/lost+found; printenv POSTIZ_SETUP_SH > /tmp/admin-setup.sh; sh /tmp/admin-setup.sh & nginx && exec pnpm run pm2"`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/uploads`
- **Start command:** `/bin/sh -c "rm -rf /data/lost+found; exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir /data --maxmemory 512mb --maxmemory-policy noeviction"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/postiz-1)
