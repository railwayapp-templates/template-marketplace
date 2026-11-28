# Deploy Formbricks Community Surveys on Railway

Formbricks 6 surveys with Hub, Cube, SpiceDB, pgvector and Valkey

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/formbricks-community-surveys)

## About

Formbricks is an open-source survey platform for link surveys, website and in-app surveys, NPS and CSAT. This template runs the AGPL community edition of Formbricks 6.2.1 with the services Formbricks 6 needs: Formbricks Hub, Cube, SpiceDB, PostgreSQL with pgvector, and Valkey, all private except the Formbricks web app.

Formbricks 6 no longer starts as a single container. It needs SpiceDB for authorization, Formbricks Hub for feedback records, Cube for its analytics layer, PostgreSQL and a Redis-compatible store for sessions and its background job queue. This template wires all seven services over Railway's private network, gives each one a generated credential, and runs migrations in the right order on first start.

You enter one value, your email address as `FORMBRICKS_OWNER_EMAIL`. Before Formbricks accepts any outside traffic it boots on loopback only and creates your owner account with the generated `FORMBRICKS_OWNER_PASSWORD`, so nobody can claim the instance before you. Copy that password from the `Formbricks` service variables, sign in, and create your organization.

PostgreSQL (5 GB volume) keeps accounts, surveys, responses and authorization data; Valkey (1 GB volume) keeps sessions and queued jobs. Email and S3 file uploads are optional and can be added with Formbricks' own variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PostgreSQL | `pgvector/pgvector:0.8.7-pg18@sha256:38681dc6eaf55308e2a4c6de392d131652dcfac70e1263e35cd9b5ea3fe39782` | Database |
| Formbricks Hub | `ghcr.io/formbricks/hub:0.14.3@sha256:63b85da9a0eb4346dd9350cd2bc82e9fe00b195756ad9a4bd50195ba874d10bc` | Worker |
| Formbricks Hub Worker | `ghcr.io/formbricks/hub:0.14.3@sha256:63b85da9a0eb4346dd9350cd2bc82e9fe00b195756ad9a4bd50195ba874d10bc` | Worker |
| Cube | [tech-progress/railway-template-formbricks](https://github.com/tech-progress/railway-template-formbricks) (branch: release-v1) (root: /) | Worker |
| Formbricks | `ghcr.io/formbricks/formbricks:6.2.1@sha256:0da58d1bf3ea86d355d8e682851fdb74b4cb19ed7d7436a82ab069db7ba2b992` | Web service |
| SpiceDB | `authzed/spicedb:v1.57.0-debug@sha256:fdeb87ac0cbc31dc977b4d6c334ae3cae708069873706099c9d350089e85fd6d` | Worker |
| Valkey | `valkey/valkey:9.1.2@sha256:418652cfb58ef879d4978c33553735d7147016032d5aefaa14c828e611eb9dfd` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | PostgreSQL | formbricks | Database Formbricks and Hub share. |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) | Generated superuser password (letters and digits). |
| `SPICEDB_DATABASE_PASSWORD` | PostgreSQL | (secret) | Generated password of the spicedb role, created with its database when the volume is first initialized. |
| `PORT` | Formbricks Hub | 8080 | Hub API listener; Railway's health check calls /health on it. |
| `API_KEY` | Formbricks Hub | (secret) | Generated API key Formbricks uses to call Hub. |
| `DATABASE_URL` | Formbricks Hub | - | Private PostgreSQL connection string; Hub shares the formbricks database. |
| `FORMBRICKS_READY_URL` | Formbricks Hub | - | Private Formbricks readiness URL. Hub waits for Formbricks' migrations before running its own. |
| `DATABASE_URL` | Formbricks Hub Worker | - | Private PostgreSQL connection string; the worker reads Hub's job queue. |
| `HUB_HEALTH_URL` | Formbricks Hub Worker | - | Private Hub health URL. The worker waits for Hub's migrations before starting. |
| `PORT` | Cube | 4000 | Cube API listener; Railway's health check calls /readyz on it. |
| `CUBEJS_DB_HOST` | Cube | - | Private PostgreSQL host. |
| `CUBEJS_DB_NAME` | Cube | formbricks | Database Cube queries. |
| `CUBEJS_DB_PASS` | Cube | - | PostgreSQL password. |
| `CUBEJS_DB_PORT` | Cube | 5432 | PostgreSQL port. |
| `CUBEJS_DB_TYPE` | Cube | postgres | Cube's PostgreSQL driver. |
| `CUBEJS_DB_USER` | Cube | (secret) | PostgreSQL user. |
| `CUBEJS_TELEMETRY` | Cube | false | Turns off Cube's usage telemetry. |
| `CUBEJS_API_SECRET` | Cube | (secret) | Generated secret that Cube uses to verify Formbricks' query tokens. |
| `CUBEJS_JWT_ISSUER` | Cube | formbricks-web | Expected issuer of Formbricks' query tokens. |
| `CUBEJS_JWT_AUDIENCE` | Cube | formbricks-cube | Expected audience of Formbricks' query tokens. |
| `CUBEJS_DB_QUERY_TIMEOUT` | Cube | 60s | Per-query PostgreSQL statement timeout. |
| `CUBEJS_EXTERNAL_DEFAULT` | Cube | false | No external pre-aggregations, so Cube Store is not needed. |
| `CUBEJS_DEFAULT_API_SCOPES` | Cube | meta,data | Cube API scopes, as upstream. |
| `CUBEJS_CACHE_AND_QUEUE_DRIVER` | Cube | memory | In-memory cache and queue; keep Cube at one replica. |
| `PORT` | Formbricks | 3000 | Formbricks listener; Railway's health check calls /health/ready on it. |
| `HOSTNAME` | Formbricks | :: | Listen on IPv4 and IPv6 so Railway private networking reaches Formbricks. |
| `REDIS_URL` | Formbricks | - | Private password-protected Valkey for sessions, rate limits and the background job queue. |
| `WEBAPP_URL` | Formbricks | - | Public Formbricks URL used in links and survey pages. Change it with BETTER_AUTH_URL if you add a custom domain. |
| `CRON_SECRET` | Formbricks | (secret) | Generated secret for Formbricks' cron API. |
| `HUB_API_KEY` | Formbricks | (secret) | API key of the private Formbricks Hub service. |
| `HUB_API_URL` | Formbricks | - | Private Formbricks Hub URL. |
| `DATABASE_URL` | Formbricks | - | Private PostgreSQL connection string for the formbricks database. |
| `AUTHZED_TOKEN` | Formbricks | (secret) | SpiceDB preshared key. |
| `CUBEJS_API_URL` | Formbricks | - | Private Cube URL. |
| `ENCRYPTION_KEY` | Formbricks | - | Generated key for two-factor secrets and single-use survey links. Do not change it after first use. |
| `AUTHZED_ENABLED` | Formbricks | true | Formbricks 6 requires SpiceDB authorization. |
| `BETTER_AUTH_URL` | Formbricks | - | Public Formbricks URL used for authentication and cookies. Keep it equal to WEBAPP_URL. |
| `AUTHZED_ENDPOINT` | Formbricks | - | Private SpiceDB gRPC endpoint. |
| `AUTHZED_INSECURE` | Formbricks | true | Plaintext gRPC to SpiceDB over Railway's private network. |
| `CUBEJS_API_SECRET` | Formbricks | (secret) | Secret Formbricks signs Cube query tokens with; shared with the Cube service. |
| `CUBEJS_JWT_ISSUER` | Formbricks | formbricks-web | Issuer claim of Cube query tokens; must match the Cube service. |
| `AUTHZED_SYSTEM_KEY` | Formbricks | formbricks | Name of the Formbricks system object in SpiceDB. |
| `BETTER_AUTH_SECRET` | Formbricks | (secret) | Generated secret that signs sessions and invite, verification and email-change tokens. |
| `TELEMETRY_DISABLED` | Formbricks | 1 | Turns off Formbricks' anonymous usage telemetry. |
| `AUTHZED_CONSISTENCY` | Formbricks | fully_consistent | SpiceDB consistency mode for permission checks. |
| `CUBEJS_JWT_AUDIENCE` | Formbricks | formbricks-cube | Audience claim of Cube query tokens; must match the Cube service. |
| `FORMBRICKS_OWNER_EMAIL` | Formbricks | - | Required. Your email address. Formbricks creates the owner account for it before its public listener opens, and refuses to start while it is empty. |
| `PASSWORD_RESET_DISABLED` | Formbricks | (secret) | No email provider is configured. Set to 0 after adding SMTP variables. |
| `TRUSTED_PROXY_HOP_COUNT` | Formbricks | 1 | X-Forwarded-For hops Formbricks trusts for the client IP behind Railway's edge; rate limits use it. |
| `FORMBRICKS_OWNER_PASSWORD` | Formbricks | (secret) | Generated password of the owner account created at first start. Sign in with it and keep it in a password manager; password reset needs email. |
| `EMAIL_VERIFICATION_DISABLED` | Formbricks | 1 | No email provider is configured. Set to 0 after adding SMTP variables. |
| `PORT` | SpiceDB | 8443 | SpiceDB HTTP listener; Railway's health check calls /healthz on it. gRPC stays on 50051. |
| `SPICEDB_LOG_LEVEL` | SpiceDB | warn | Warnings and errors only; info logs every gRPC call. |
| `SPICEDB_LOG_FORMAT` | SpiceDB | json | JSON logs. |
| `SPICEDB_HTTP_ENABLED` | SpiceDB | true | Enables SpiceDB's HTTP listener for the health check. |
| `SPICEDB_DATASTORE_ENGINE` | SpiceDB | postgres | SpiceDB stores relationships in PostgreSQL. |
| `SPICEDB_DATASTORE_CONN_URI` | SpiceDB | - | Private connection string for SpiceDB's own role and database. |
| `SPICEDB_GRPC_PRESHARED_KEY` | SpiceDB | - | Generated key that Formbricks presents to SpiceDB. |
| `SPICEDB_SKIP_RELEASE_CHECK` | SpiceDB | true | Skips SpiceDB's check for newer releases at start. |
| `SPICEDB_DATASTORE_CONN_POOL_READ_MAX_OPEN` | SpiceDB | 8 | Read connection pool cap, sized for one small PostgreSQL. |
| `SPICEDB_DATASTORE_CONN_POOL_READ_MIN_OPEN` | SpiceDB | 2 | Read connections kept open. |
| `SPICEDB_DATASTORE_CONN_POOL_WRITE_MAX_OPEN` | SpiceDB | 4 | Write connection pool cap. |
| `SPICEDB_DATASTORE_CONN_POOL_WRITE_MIN_OPEN` | SpiceDB | 1 | Write connections kept open. |
| `VALKEY_PASSWORD` | Valkey | (secret) | Generated Valkey password. |

## Configuration

- **Start command:** `/bin/sh -ec 'case "${SPICEDB_DATABASE_PASSWORD:-}" in ""|*[!A-Za-z0-9]*) echo "Refusing to start: SPICEDB_DATABASE_PASSWORD must be letters and digits." >&2; exit 64;; esac; if [ "${#SPICEDB_DATABASE_PASSWORD}" -lt 24 ]; then echo "Refusing to start: SPICEDB_DATABASE_PASSWORD must have at least 24 characters." >&2; exit 64; fi; mkdir -p /docker-entrypoint-initdb.d; printf "CREATE ROLE spicedb LOGIN PASSWORD \$spicedb\$%s\$spicedb\$;\nCREATE DATABASE spicedb OWNER spicedb;\n" "$SPICEDB_DATABASE_PASSWORD" > /docker-entrypoint-initdb.d/10-spicedb.sql; chown postgres:postgres /docker-entrypoint-initdb.d/10-spicedb.sql; chmod 0600 /docker-entrypoint-initdb.d/10-spicedb.sql; exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -ec 'until wget -q -O /dev/null "$FORMBRICKS_READY_URL"; do echo "Waiting for Formbricks migrations"; sleep 3; done; GOOSE_DRIVER=postgres GOOSE_DBSTRING="$DATABASE_URL" /usr/local/bin/goose -dir /app/migrations up; PGUSER=$(printf "%s" "$DATABASE_URL" | sed -E "s#^[a-z]+://([^:@/]+):.*#\1#") PGPASSWORD=$(printf "%s" "$DATABASE_URL" | sed -E "s#^[a-z]+://[^:@/]+:([^@]+)@.*#\1#") PGHOST=$(printf "%s" "$DATABASE_URL" | sed -E "s#^[^@]+@([^:/?]+).*#\1#") PGPORT=$(printf "%s" "$DATABASE_URL" | sed -E "s#^[^@]+@[^:/?]+:([0-9]+).*#\1#") PGDATABASE=$(printf "%s" "$DATABASE_URL" | sed -E "s#^[^@]+@[^/]+/([^?]+).*#\1#") PGSSLMODE=disable /usr/local/bin/river migrate-up; exec /app/hub-api'`
- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -ec 'until wget -q -O /dev/null "$HUB_HEALTH_URL"; do echo "Waiting for the Hub API"; sleep 3; done; exec /app/hub-worker'`
- **Healthcheck:** `/readyz`
- **Start command:** `/bin/sh -ec 'owner=$(printf "%s" "${FORMBRICKS_OWNER_EMAIL:-}" | tr -d " \t\r" | tr "A-Z" "a-z"); case "$owner" in ""|*[!a-z0-9._%+@-]*) echo "Refusing to start: set FORMBRICKS_OWNER_EMAIL to the email address of the first administrator." >&2; exit 64;; esac; if ! printf "%s" "$owner" | grep -Eq "^[a-z0-9._%+-]+@[a-z0-9-]+([.][a-z0-9-]+)*[.][a-z]{2,}$"; then echo "Refusing to start: FORMBRICKS_OWNER_EMAIL is not a plain email address." >&2; exit 64; fi; if [ "$owner" = "bootstrap-sentinel@formbricks.invalid" ]; then echo "Refusing to start: FORMBRICKS_OWNER_EMAIL is reserved for the sign-up sentinel." >&2; exit 64; fi; case "${FORMBRICKS_OWNER_PASSWORD:-}" in ""|*[!A-Za-z0-9]*) echo "Refusing to start: FORMBRICKS_OWNER_PASSWORD must be letters and digits." >&2; exit 64;; esac; case "$FORMBRICKS_OWNER_PASSWORD" in *[A-Z]*) ;; *) echo "Refusing to start: FORMBRICKS_OWNER_PASSWORD needs a capital letter." >&2; exit 64;; esac; case "$FORMBRICKS_OWNER_PASSWORD" in *[0-9]*) ;; *) echo "Refusing to start: FORMBRICKS_OWNER_PASSWORD needs a digit." >&2; exit 64;; esac; if [ "${#FORMBRICKS_OWNER_PASSWORD}" -lt 16 ] || [ "${#FORMBRICKS_OWNER_PASSWORD}" -gt 128 ]; then echo "Refusing to start: FORMBRICKS_OWNER_PASSWORD must have 16 to 128 characters." >&2; exit 64; fi; export NODE_ENV=production; node /home/nextjs/validate-env.mjs --server; db_host=$(printf "%s" "$DATABASE_URL" | sed -E "s#^[a-z]+://[^@]*@([^:/?]+).*#\1#"); until nc -z -w 3 "$db_host" 5432; do echo "Waiting for PostgreSQL"; sleep 2; done; timeout 300 node packages/database/dist/scripts/apply-migrations.js; timeout 60 node packages/database/dist/scripts/create-saml-database.js; n=0; until formbricks-authzed upgrade prepare; do n=$((n + 1)); if [ "$n" -ge 60 ]; then echo "Formbricks could not prepare SpiceDB." >&2; exit 1; fi; echo "Waiting for SpiceDB"; sleep 5; done; printf "%s" "InVzZSBzdHJpY3QiOwovLyBPd25lciBib290c3RyYXAgZ3VhcmQgZm9yIHNjcmlwdHMvZm9ybWJyaWNrcy1zdGFydC5zaCwgd2hpY2ggZW1iZWRzIHRoaXMgZmlsZSBhcwovLyBiYXNlNjQgYW5kIGV4cGxhaW5zIGl0LiBJbnZhcmlhbnQ6IGV2ZXJ5IHN0YXJ0IGluc2VydHMgdGhlIHNlbnRpbmVsICgicG9zdCIpCi8vIGJlZm9yZSBGb3JtYnJpY2tzIGxpc3RlbnMgcHVibGljbHksIGFuZCBub3RoaW5nIGRlbGV0ZXMgaXQuICJwcmUiIHRoZXJlZm9yZQovLyBjaGFuZ2VzIG5vdGhpbmcgb25jZSB0aGUgc2VudGluZWwgZXhpc3RzLiBXaXRob3V0IGl0IG5vIGxpc3RlbmVyIGhhcyBldmVyIGJlZW4KLy8gcHVibGljLCBzbyByb3dzIHdpdGhvdXQgY3JlZGVudGlhbCBvciBtZW1iZXJzaGlwIGNvbWUgb25seSBmcm9tIGFuIGludGVycnVwdGVkCi8vIGJvb3RzdHJhcCBhbmQgYXJlIHJlbW92ZWQ7ICJmcmVzaCIgbWVhbnMgbm8gdXNlciBpcyBsZWZ0Lgpjb25zdCB7IGNyZWF0ZVJlcXVpcmUgfSA9IHJlcXVpcmUoIm5vZGU6bW9kdWxlIik7CmNvbnN0IHsgcmFuZG9tQnl0ZXMgfSA9IHJlcXVpcmUoIm5vZGU6Y3J5cHRvIik7CmNvbnN0IHsgQ2xpZW50IH0gPSBjcmVhdGVSZXF1aXJlKCIvaG9tZS9uZXh0anMvcGFja2FnZXMvZGF0YWJhc2UvcGFja2FnZS5qc29uIikoInBnIik7Cgpjb25zdCBTRU5USU5FTF9FTUFJTCA9ICJib290c3RyYXAtc2VudGluZWxAZm9ybWJyaWNrcy5pbnZhbGlkIjsKY29uc3QgbW9kZSA9IHByb2Nlc3MuYXJndlsyXTsKCmNvbnN0IHNlbnRpbmVsUm93cyA9IChkYikgPT4KICBkYi5xdWVyeSgKICAgIGBTRUxFQ1QgdS4iaXNBY3RpdmUiIEFTIGFjdGl2ZSwKICAgICAgICAgICAgRVhJU1RTIChTRUxFQ1QgMSBGUk9NICJBY2NvdW50IiBhIFdIRVJFIGEuInVzZXJJZCIgPSB1LmlkKSBBUyBjcmVkZW50aWFsLAogICAgICAgICAgICBFWElTVFMgKFNFTEVDVCAxIEZST00gIk1lbWJlcnNoaXAiIG0gV0hFUkUgbS4idXNlcklkIiA9IHUuaWQpIEFTIG1lbWJlcgogICAgICAgRlJPTSAiVXNlciIgdSBXSEVSRSBsb3dlcih1LmVtYWlsKSA9ICQxYCwKICAgIFtTRU5USU5FTF9FTUFJTF0KICApOwoKY29uc3QgbWFpbiA9IGFzeW5jICgpID0+IHsKICBpZiAobW9kZSAhPT0gInByZSIgJiYgbW9kZSAhPT0gInBvc3QiKSB0aHJvdyBuZXcgRXJyb3IoInVzYWdlOiBmb3JtYnJpY2tzLWd1YXJkLmNqcyBwcmUgfCBwb3N0Iik7CiAgY29uc3QgdXJsID0gbmV3IFVSTChwcm9jZXNzLmVudi5EQVRBQkFTRV9VUkwpOwogIHVybC5zZWFyY2hQYXJhbXMuZGVsZXRlKCJzY2hlbWEiKTsKICBjb25zdCBkYiA9IG5ldyBDbGllbnQoeyBjb25uZWN0aW9uU3RyaW5nOiB1cmwudG9TdHJpbmcoKSB9KTsKICBhd2FpdCBkYi5jb25uZWN0KCk7CiAgdHJ5IHsKICAgIGF3YWl0IGRiLnF1ZXJ5KCJCRUdJTiIpOwogICAgYXdhaXQgZGIucXVlcnkoJ0xPQ0sgVEFCTEUgIlVzZXIiIElOIFNIQVJFIFJPVyBFWENMVVNJVkUgTU9ERScpOwogICAgY29uc3Qgc2VudGluZWwgPSBhd2FpdCBzZW50aW5lbFJvd3MoZGIpOwogICAgaWYgKHNlbnRpbmVsLnJvd3Muc29tZSgocm93KSA9PiByb3cuYWN0aXZlIHx8IHJvdy5jcmVkZW50aWFsIHx8IHJvdy5tZW1iZXIpKSB7CiAgICAgIHRocm93IG5ldyBFcnJvcihgJHtTRU5USU5FTF9FTUFJTH0gaXMgYSByZWFsIGFjY291bnQ7IHJlZnVzaW5nIHRvIGNvbnRpbnVlYCk7CiAgICB9CiAgICBpZiAobW9kZSA9PT0gInByZSIpIHsKICAgICAgaWYgKHNlbnRpbmVsLnJvd0NvdW50ID09PSAxKSB7CiAgICAgICAgY29uc29sZS5sb2coImluaXRpYWxpemVkIik7CiAgICAgIH0gZWxzZSB7CiAgICAgICAgY29uc3Qgb3JwaGFucyA9IGF3YWl0IGRiLnF1ZXJ5KAogICAgICAgICAgYERFTEVURSBGUk9NICJVc2VyIiB1CiAgICAgICAgICAgIFdIRVJFIE5PVCBFWElTVFMgKFNFTEVDVCAxIEZST00gIkFjY291bnQiIGEgV0hFUkUgYS4idXNlcklkIiA9IHUuaWQpCiAgICAgICAgICAgICAgQU5EIE5PVCBFWElTVFMgKFNFTEVDVCAxIEZST00gIk1lbWJlcnNoaXAiIG0gV0hFUkUgbS4idXNlcklkIiA9IHUuaWQpYAogICAgICAgICk7CiAgICAgICAgaWYgKG9ycGhhbnMucm93Q291bnQgPiAwKSBjb25zb2xlLmVycm9yKGBSZW1vdmVkICR7b3JwaGFucy5yb3dDb3VudH0gYWNjb3VudCByb3cocykgbGVmdCB3aXRob3V0IGEgY3JlZGVudGlhbCBieSBhbiBpbnRlcnJ1cHRlZCBib290c3RyYXAuYCk7CiAgICAgICAgY29uc3QgdXNlcnMgPSBhd2FpdCBkYi5xdWVyeSgnU0VMRUNUIGNvdW50KCopOjppbnQgQVMgbiBGUk9NICJVc2VyIicpOwogICAgICAgIGNvbnNvbGUubG9nKHVzZXJzLnJvd3NbMF0ubiA9PT0gMCA/ICJmcmVzaCIgOiAiaW5pdGlhbGl6ZWQiKTsKICAgICAgfQogICAgfSBlbHNlIHsKICAgICAgaWYgKHNlbnRpbmVsLnJvd0NvdW50ID09PSAwKSB7CiAgICAgICAgYXdhaXQgZGIucXVlcnkoCiAgICAgICAgICBgSU5TRVJUIElOVE8gIlVzZXIiIChpZCwgdXBkYXRlZF9hdCwgbmFtZSwgZW1haWwsICJpc0FjdGl2ZSIpIFZBTFVFUyAoJDEsIG5vdygpLCAkMiwgJDMsIGZhbHNlKWAsCiAgICAgICAgICBbInMiICsgcmFuZG9tQnl0ZXMoMTgpLnRvU3RyaW5nKCJoZXgiKS5zbGljZSgwLCAyNCksICJCb290c3RyYXAgc2VudGluZWwgKGtlZXBzIHNpZ24tdXAgY2xvc2VkOyBkbyBub3QgZGVsZXRlKSIsIFNFTlRJTkVMX0VNQUlMXQogICAgICAgICk7CiAgICAgIH0KICAgICAgY29uc3QgY3JlZGVudGlhbGVkID0gYXdhaXQgZGIucXVlcnkoJ1NFTEVDVCBjb3VudCgqKTo6aW50IEFTIG4gRlJPTSAiVXNlciIgdSBXSEVSRSBFWElTVFMgKFNFTEVDVCAxIEZST00gIkFjY291bnQiIGEgV0hFUkUgYS4idXNlcklkIiA9IHUuaWQpJyk7CiAgICAgIGlmIChjcmVkZW50aWFsZWQucm93c1swXS5uID09PSAwKSBjb25zb2xlLmVycm9yKCJXYXJuaW5nOiBubyBhY2NvdW50IHdpdGggYSBjcmVkZW50aWFsIGV4aXN0czsgRm9ybWJyaWNrcyBzdGF5cyBjbG9zZWQgdW50aWwgb25lIGlzIHJlc3RvcmVkIChzZWUgUkVBRE1FKS4iKTsKICAgIH0KICAgIGF3YWl0IGRiLnF1ZXJ5KCJDT01NSVQiKTsKICB9IGNhdGNoIChlcnJvcikgewogICAgYXdhaXQgZGIucXVlcnkoIlJPTExCQUNLIikuY2F0Y2goKCkgPT4gdW5kZWZpbmVkKTsKICAgIHRocm93IGVycm9yOwogIH0gZmluYWxseSB7CiAgICBhd2FpdCBkYi5lbmQoKTsKICB9Cn07CgptYWluKCkuY2F0Y2goKGVycm9yKSA9PiB7CiAgY29uc29sZS5lcnJvcihgRm9ybWJyaWNrcyBib290c3RyYXAgZ3VhcmQgZmFpbGVkOiAke2Vycm9yLm1lc3NhZ2V9YCk7CiAgcHJvY2Vzcy5leGl0KDEpOwp9KTsK" | base64 -d > /tmp/formbricks-guard.cjs; state=$(node /tmp/formbricks-guard.cjs pre); HOSTNAME=127.0.0.1 env -u FORMBRICKS_OWNER_PASSWORD node apps/web/online-server.js & pid=$!; trap "kill -TERM $pid 2>/dev/null; exit 143" TERM INT; until wget -q -O /dev/null "http://127.0.0.1:${PORT}/health/ready"; do if ! kill -0 "$pid" 2>/dev/null; then echo "Formbricks exited during the provisioning boot." >&2; exit 1; fi; sleep 2; done; umask 077; [ "$state" != fresh ] || action=$(node -e "const [file, name, source] = process.argv.slice(1); const actions = require(file).node; const ids = Object.keys(actions).filter((id) => actions[id].exportedName === name && actions[id].filename === source); if (ids.length !== 1) process.exit(1); console.log(ids[0]);" /home/nextjs/apps/web/.next/server/server-reference-manifest.json createUserAction apps/web/modules/auth/signup/actions.ts); [ "$state" != fresh ] || printf "[{\"name\":\"Owner\",\"email\":\"%s\",\"password\":\"%s\"}]" "$owner" "$FORMBRICKS_OWNER_PASSWORD" > /tmp/formbricks-owner.json; [ "$state" != fresh ] || wget -q -O /tmp/formbricks-owner.out --header "Next-Action: $action" --header "Accept: text/x-component" --header "Content-Type: text/plain;charset=UTF-8" --header "Origin: http://127.0.0.1:${PORT}" --post-file /tmp/formbricks-owner.json "http://127.0.0.1:${PORT}/setup/signup" || true; rm -f /tmp/formbricks-owner.json; [ "$state" != fresh ] || grep -q "\"data\":{\"success\":true}" /tmp/formbricks-owner.out 2>/dev/null || { echo "Owner bootstrap failed; stopping." >&2; kill -TERM "$pid"; wait "$pid" || true; exit 1; }; rm -f /tmp/formbricks-owner.out; [ "$state" != fresh ] || printf "{\"email\":\"%s\",\"password\":\"%s\"}" "$owner" "$FORMBRICKS_OWNER_PASSWORD" > /tmp/formbricks-signin.json; [ "$state" != fresh ] || wget -q -O /dev/null --header "Content-Type: application/json" --post-file /tmp/formbricks-signin.json "http://127.0.0.1:${PORT}/api/auth/sign-in/email" || { rm -f /tmp/formbricks-signin.json; echo "The new owner account cannot sign in; stopping." >&2; kill -TERM "$pid"; wait "$pid" || true; exit 1; }; rm -f /tmp/formbricks-signin.json; node /tmp/formbricks-guard.cjs post; [ "$state" = fresh ] && echo "Created the Formbricks owner account for $owner." || echo "Formbricks already has an owner account."; kill -TERM "$pid" 2>/dev/null || true; wait "$pid" || true; trap - TERM INT; exec env -u FORMBRICKS_OWNER_PASSWORD node apps/web/online-server.js'`
- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -ec 'n=0; until spicedb datastore migrate head; do n=$((n + 1)); if [ "$n" -ge 60 ]; then echo "SpiceDB could not migrate its datastore." >&2; exit 1; fi; echo "Waiting for PostgreSQL"; sleep 5; done; exec spicedb serve --telemetry-endpoint=""'`
- **Healthcheck:** `/healthz`
- **Start command:** `/bin/sh -ec 'case "${VALKEY_PASSWORD:-}" in ""|*[!A-Za-z0-9]*) echo "Refusing to start: VALKEY_PASSWORD must be letters and digits." >&2; exit 64;; esac; umask 077; printf "requirepass %s\n" "$VALKEY_PASSWORD" > /tmp/valkey-railway.conf; chown valkey:valkey /tmp/valkey-railway.conf; cd /data; exec docker-entrypoint.sh /tmp/valkey-railway.conf --appendonly yes --maxmemory-policy noeviction'`
- **Volume:** `/data`

**Category:** Analytics · **Languages:** JavaScript, Shell, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/formbricks-community-surveys)
