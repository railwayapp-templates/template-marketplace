# Deploy Teable on Railway

Airtable-style spreadsheet database with Postgres, Redis and file storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/teable-2)

## About

[Teable](https://github.com/teableio/teable) is an Airtable-style spreadsheet database backed by private PostgreSQL and Redis, with persistent local attachments. Basic tables do not require a model-provider key or paid feature license.

[Deploy Teable on Railway](https://railway.com/deploy/teable-2)

This template deploys three container images directly, each pinned by digest. **No GitHub repository, source fork, or build setup is required.**

| Service | Image | Networking | Persistent mount |
| --- | --- | --- | --- |
| Teable | `ghcr.io/teableio/teable:release.2026-11-18T03-31-20Z.3959` | Public HTTPS to port 3000 | `/app/.assets` |
| PostgreSQL | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Private port 5432; no public TCP proxy | `/var/lib/postgresql/data` |
| Redis | `redis:8.10.3` | Private port 6379; no public TCP proxy | `/data` |

Use one Teable replica with local attachment storage. First boot applies database migrations and creates the administrator before the public port opens. Allow up to 600 seconds for `/health`; upstream recommends at least 4 GB RAM and two CPU cores for the stack.

### First deployment and sign-in

1. **Before deploying, set `TEABLE_ADMIN_EMAIL`** on the Teable service to your own address. The default is `admin@example.com`.
2. Deploy all three services and wait for them to become healthy.
3. Copy the generated **`TEABLE_ADMIN_PASSWORD`** from the Teable service's Variables tab, open the app's HTTPS domain and sign in with that email and password. The variable is only used on the first boot; change your password in Teable's account settings afterwards if you like.
4. **Self-signup is closed from the start.** Nobody else can create an account, and the first visitor does not become administrator. To let people sign up, open `/admin/setting` (Instance settings) and switch on "Allow creating new accounts"; switch it off when they are done. The template never changes that setting again.

Teable itself has no environment variable for registration, so the Teable start command handles this: on an empty database it starts Teable on an internal port the public domain does not reach, creates the administrator through Teable's signup API, closes self-signup through the admin settings API, and only then starts Teable on port 3000.

**The deployment fails rather than opening the app** when `TEABLE_ADMIN_EMAIL` or `TEABLE_ADMIN_PASSWORD` is empty on a new database, when the password lacks a letter or a digit, when a database read fails, when any bootstrap step fails, when the database has users but sign-up was never closed, or the stored sign-up setting is neither true nor false, and the variables do not name an existing administrator. Fix the variable or the cause and redeploy.

### Connection and session settings

- `DATABASE_URL` and `PRISMA_DATABASE_URL` reference `${{Postgres.DATABASE_URL}}`; `BACKEND_CACHE_REDIS_URI` references `${{Redis.REDIS_URL}}`.
- `PUBLIC_ORIGIN=https://${{RAILWAY_PUBLIC_DOMAIN}}` is the exact app HTTPS origin without a trailing slash. For a custom domain, update it to that origin and redeploy.
- `BACKEND_SESSION_COOKIE_SECURE=true` and `BACKEND_TRUST_PROXY=1` account for Railway's single ingress hop. Reassess the trust count if you add another proxy; do not disable Secure cookies.
- Keep the generated `SECRET_KEY`, database password and Redis password private and stable across restarts.

| Service | Runtime defaults |
| --- | --- |
| PostgreSQL | `POSTGRES_USER=postgres`, `POSTGRES_DB=railway`, `PGDATA=/var/lib/postgresql/data/pgdata`, `PGPORT=5432`, `SSL_CERT_DAYS=820`, `RAILWAY_DEPLOYMENT_DRAINING_SECONDS=60` |
| Redis | `REDISUSER=default`, `REDISPORT=6379`, authenticated AOF persistence and snapshots |
| Teable | `PORT=3000`, healthcheck timeout 600 seconds, `TEABLE_ADMIN_EMAIL`, generated `TEABLE_ADMIN_PASSWORD`, generated `SANDBOX_JWT_SECRET`, `SANDBOX_HOST=127.0.0.1` |

### Persistent storage and permissions

PostgreSQL stores accounts, schemas and rows. The Teable volume stores attachment bytes. Redis is the authenticated cache and session store, with AOF and snapshots.

Teable runs as the image's unprivileged `nodejs` user; the start command runs as root only long enough to give the attachment volume to that user. It also passes Railway's stop signal to Teable, so redeploys shut it down gracefully. The script sandbox that Teable runs inside its container listens only on loopback and signs its tokens with a generated `SANDBOX_JWT_SECRET`, not the public default. The Redis start command sets its mount to `redis:redis` with mode 700 before the image entrypoint drops privileges, because Railway's root-owned `lost+found` stops the entrypoint's own fix, and it passes the Redis password as configuration on stdin rather than as a command-line argument.

Back up PostgreSQL, attachments, Redis and secrets together; volumes and AOF are not backups. **PostgreSQL 17 is for fresh volumes only. Do not attach an existing PostgreSQL 18 volume.** Teable migrates its database on start and cannot return to an older release afterwards.

### Validation scope

Before release, the stack was run locally with these images and start commands. The checks covered:

- the administrator bootstrap, including refusal of an anonymous sign-up sent the moment the app first answered;
- administrator login and wrong-password, unknown-account and anonymous denial;
- table, row and attachment writes, with byte-exact readback;
- reopening and closing sign-up;
- graceful shutdown, and persistence of sessions, logins, rows, attachments and the sign-up setting after restarting all three services;
- an upgrade from the previous Teable release's volumes.

SMTP, paid integrations, backup and restore, and production load need separate validation.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.10.3@sha256:1f88291b4c57bdf249f02eb085a8669889b2d2954e91d4de5118a5da6b78dd53` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17@sha256:5e806d28c18198f933d25e79989470a47a938f465bf0634e030b416961b3463e` | Database |
| teable | `ghcr.io/teableio/teable:release.2026-11-18T03-31-20Z.3959@sha256:c44d62bbdc8fc2182259e0956f26c5732b88affe8250263251b16c07a78ce216` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDISPORT` | Redis | 6379 |
| `REDISUSER` | Redis | default |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `TZ` | teable | UTC |
| `PORT` | teable | 3000 |
| `SECRET_KEY` | teable | (secret) |
| `SANDBOX_HOST` | teable | 127.0.0.1 |
| `SANDBOX_JWT_SECRET` | teable | (secret) |
| `TEABLE_ADMIN_EMAIL` | teable | admin@example.com |
| `BACKEND_TRUST_PROXY` | teable | 1 |
| `TEABLE_ADMIN_PASSWORD` | teable | (secret) |
| `NEXT_ENV_IMAGES_ALL_REMOTE` | teable | true |
| `BACKEND_SESSION_COOKIE_SECURE` | teable | true |

## Configuration

- **Start command:** `/bin/bash -c 'chown redis:redis "$RAILWAY_VOLUME_MOUNT_PATH" && chmod 700 "$RAILWAY_VOLUME_MOUNT_PATH" && exec docker-entrypoint.sh redis-server - --appendonly yes --save 60 1 --dir "$RAILWAY_VOLUME_MOUNT_PATH" <<< "requirepass \"$REDIS_PASSWORD\""'`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c 'set -u; cd /app; log() { echo "[template] $*"; }; find /app/.assets -xdev ! -user nodejs -exec chown -h nodejs:nodejs {} +; child=0; run() { setsid setpriv --reuid=nodejs --regid=nodejs --init-groups scripts/start.sh & child=$!; }; halt() { [ "$child" -gt 0 ] || return 0; kill -TERM -- "-$child" 2>/dev/null; for i in $(seq 1 25); do kill -0 -- "-$child" 2>/dev/null || return 0; sleep 1; done; kill -KILL -- "-$child" 2>/dev/null; }; trap "halt; exit 143" TERM INT; db() { [[ "$PRISMA_DATABASE_URL" =~ ^postgres(ql)?://([^:@/]+):([^@/]*)@([^:/?]+)(:([0-9]+))?/([^?]+) ]] || return 2; PGUSER="${BASH_REMATCH[2]}" PGPASSWORD="${BASH_REMATCH[3]}" PGHOST="${BASH_REMATCH[4]}" PGPORT="${BASH_REMATCH[6]:-5432}" PGDATABASE="${BASH_REMATCH[7]}" psql -XqtA -v ON_ERROR_STOP=1 -c "$1"; }; printf -v q "\x27"; email="${TEABLE_ADMIN_EMAIL:-}"; password="${TEABLE_ADMIN_PASSWORD:-}"; die() { log "$* The public port stays closed."; exit 1; }; tables="$(db "select count(*) from pg_tables where schemaname = current_schema() and tablename in (${q}users${q}, ${q}setting${q})")" || die "cannot read the database tables."; case "$tables" in 0|1) state=fresh;; 2) state="$(db "select case when not exists (select 1 from users where is_system is null) then ${q}fresh${q} when not exists (select 1 from setting where name = ${q}disallowSignUp${q}) then ${q}users${q} when exists (select 1 from setting where name = ${q}disallowSignUp${q} and content = ${q}true${q}) then ${q}done${q} when exists (select 1 from setting where name = ${q}disallowSignUp${q} and content = ${q}false${q}) then ${q}reopened${q} else ${q}invalid${q} end")" || die "cannot read the users and the sign-up setting.";; *) die "unexpected answer about the database tables.";; esac; if [ "$state" = users ] || [ "$state" = invalid ]; then   admins="$(db "select lower(email) from users where is_admin")" || die "cannot read the administrators.";   found=no;   if [ -n "$email" ] && [ -n "$password" ]; then while read -r e; do [ "$e" = "${email,,}" ] && found=yes; done <<< "$admins"; fi;   if [ "$found" = yes ]; then state=resume;   elif [ "$state" = users ] && [ "${TEABLE_LEGACY_OPEN_SIGNUP:-}" = true ]; then state=legacy-open;   elif [ "$state" = users ]; then die "the database has users but self-signup was never closed. Either set TEABLE_ADMIN_EMAIL and TEABLE_ADMIN_PASSWORD to an existing administrator, and the template closes self-signup before opening, or, only to finish a 1.0.x upgrade by hand, set TEABLE_LEGACY_OPEN_SIGNUP=true, which opens with self-signup on (unsafe).";   else die "the stored sign-up setting (disallowSignUp) is neither true nor false, so whether self-signup is closed is unknown. Set TEABLE_ADMIN_EMAIL and TEABLE_ADMIN_PASSWORD to an existing administrator, and the template closes self-signup before opening.";   fi; fi; case "$state" in fresh|done|reopened|resume|legacy-open) ;; *) die "unexpected database state: $state.";; esac; log "administrator bootstrap state: $state"; if [ "$state" = reopened ]; then   log "an administrator reopened self-signup at /admin/setting (disallowSignUp is false), so anyone who finds this URL can create an account; switch Allow creating new accounts off there to close it"; elif [ "$state" = legacy-open ]; then   log "TEABLE_LEGACY_OPEN_SIGNUP=true: self-signup is OPEN and anyone who finds this URL can create an account; close it at /admin/setting, then delete TEABLE_LEGACY_OPEN_SIGNUP"; elif [ "$state" = fresh ] || [ "$state" = resume ]; then   [ -n "$email" ] && [ -n "$password" ] || die "TEABLE_ADMIN_EMAIL and TEABLE_ADMIN_PASSWORD must both be set to create the administrator.";   [[ ${#password} -ge 8 && "$password" =~ [A-Za-z] && "$password" =~ [0-9] ]] || die "TEABLE_ADMIN_PASSWORD needs at least 8 characters with a letter and a digit.";   t="$(mktemp -d)"; : > "$t/cookie";   api() { curl -sS -o "$t/body" -D "$t/head" -w "%{http_code}" -H "X-Forwarded-Proto: https" -H "Content-Type: application/json" -H @"$t/cookie" -X "$1" --data-binary @- "http://127.0.0.1:3199$2"; };   creds() { node -e "process.stdout.write(JSON.stringify({email: process.env.TEABLE_ADMIN_EMAIL, password: process.env.TEABLE_ADMIN_PASSWORD}))"; };   keep() { sed -n "s/^[Ss]et-[Cc]ookie: \(auth_session=[^;]*\).*/Cookie: \1/p" "$t/head" > "$t/cookie"; [ -s "$t/cookie" ]; };   log "starting Teable on internal port 3199 to create the administrator before the public port opens";   PORT=3199 run;   for i in $(seq 1 300); do curl -fsS -o /dev/null http://127.0.0.1:3199/health && break; kill -0 "$child" 2>/dev/null || die "Teable exited during the administrator bootstrap."; sleep 2; done;   if [ "$state" = fresh ]; then path=/api/auth/signup; want=201; else path=/api/auth/signin; want=200; fi;   code="$(creds | api POST "$path")"; [ "$code" = "$want" ] && keep || { halt; die "administrator $path returned HTTP $code."; };   code="$(echo "{\"disallowSignUp\":true}" | api PATCH /api/admin/setting)"; [ "$code" = 200 ] || { halt; die "closing self-signup returned HTTP $code."; };   echo "{}" | api POST /api/auth/signout > /dev/null;   rm -rf "$t";   log "administrator $email is ready and self-signup is closed; reopen it at /admin/setting";   halt; child=0; fi; run; wait "$child"; status=$?; halt; exit "$status"'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.assets`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/teable-2)
