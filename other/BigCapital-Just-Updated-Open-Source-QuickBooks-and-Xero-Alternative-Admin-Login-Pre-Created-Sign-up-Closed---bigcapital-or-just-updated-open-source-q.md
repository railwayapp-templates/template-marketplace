# Deploy BigCapital | (Just Updated) Open-Source QuickBooks and Xero Alternative, Admin Login Pre-Created, Sign-up Closed on Railway

BigCapital accounting, invoicing and bookkeeping, QuickBooks alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bigcapital-or-just-updated-open-source-q)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the owner login, every secret and the database password are generated, the owner account is created before the site is reachable, and sign-up is closed to everyone else. BigCapital is open-source accounting and bookkeeping software with invoicing, bills, inventory, expenses, banking, multi-currency and financial reports, a self-hosted alternative to QuickBooks, Xero and FreshBooks.

This template runs four services: **bigcapital**, the official BigCapital 0.25.48 server and web app images pinned by digest and joined in one thin wrapper, which owns the one public domain on port 8080 with an HTTP healthcheck at `/api/system_db`; **database**, MariaDB 11.8 with a volume at `/var/lib/mysql`, holding the system database and one database per company; **cache**, Redis with a volume at `/data` for the job queue and cache; and **gotenberg**, the PDF renderer that turns invoices and reports into PDF files.

**What the wrapper fixes.** Stock BigCapital ships an Envoy proxy, a separate web app image and a one-shot migration container, and leaves sign-up open: whoever reaches the sign-up page first owns the books. The wrapper runs the database migrations, starts the API with sign-up restricted to `ADMIN_EMAIL`, creates that owner account from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, and only then opens the public port, where a small front door serves the web app and forwards `/api` to the server. A stranger who reaches the domain finds the account taken and registration closed. Redeploys keep the owner, the companies and every ledger entry.

**Using it.** Open your domain and sign in with the owner e-mail and password, then set up your organization (company name, currency, fiscal year). An agent can sign in through the API as below and send the bearer token with the `organization-id` header on every call. Organization setup is one call, `POST /api/organization/build` (company name, country, base currency, time zone, fiscal year, language), which the script below makes; until it runs, tenant routes answer 401. E-mail delivery, file attachments (they need an S3-compatible store: set `S3_ENDPOINT`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` on the `bigcapital` service) and the ClickHouse analytics sink are off.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `bigcapital` service)
- Private URL: `http://bigcapital.railway.internal:3000` (the API itself, without the sign-up guard; the public port 8080 is the guarded front door)
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `bigcapital` service (plain text)
- Auth: `POST /api/auth/signin` with a JSON body of `email` and `password` returns `access_token` and `organization_id`; send `Authorization: Bearer ACCESS_TOKEN` and `organization-id: ORGANIZATION_ID` on every API call, and API routes answer 401 without the token
- Health: `GET /api/system_db` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cache | `redis:8.8.3@sha256:eb1aa641bc5380ed14442398e45a5a51aeaaac919fab811e4f134eb77c71dd2d` | Database |
| bigcapital | `ghcr.io/bon5co/bigcapital-railway:0.25.48@sha256:145776496115805e35a7bba0043fd26a7f2801f1efb6b099bfc95610c8ba558a` | Web service |
| gotenberg | `gotenberg/gotenberg:8@sha256:f29984bd1e226bf1b93ba90af06000afa8b315853e99d27b9aaa41b93f15c769` | Worker |
| database | `mariadb:11.8@sha256:6422478cb8e159f080fb1d8ccf65101e26fe51385787fde7d16c3b165a331f15` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DB_PASSWORD` | bigcapital | (secret) |
| `ADMIN_PASSWORD` | bigcapital | (secret) |
| `APP_JWT_SECRET` | bigcapital | (secret) |
| `MARIADB_ROOT_PASSWORD` | database | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; echo "[railway] redis owner=$(stat -c %u:%g /data)"; chown -R redis:redis /data; exec docker-entrypoint.sh redis-server --port 6379 --bind "* -::*" --protected-mode no --dir /data --appendonly yes --appendfsync everysec --maxmemory-policy noeviction'`
- **Volume:** `/data`
- **Healthcheck:** `/api/system_db`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'echo "[railway] gotenberg port=$PORT uid=$(id -u)"; exec /usr/bin/tini -- gotenberg --api-port-from-env=PORT --chromium-auto-start'`
- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; export MARIADB_DATABASE=bigcapital_system; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/bigcapital-or-just-updated-open-source-q)
