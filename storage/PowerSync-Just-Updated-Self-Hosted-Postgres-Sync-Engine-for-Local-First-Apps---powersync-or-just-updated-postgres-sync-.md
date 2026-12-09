# Deploy PowerSync | (Just Updated) Self-Hosted Postgres Sync Engine for Local-First Apps on Railway

PowerSync self-hosted sync engine with Postgres, JWT keys and demo table

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/powersync-or-just-updated-postgres-sync-)

## About

PowerSync is a self-hosted Postgres sync engine for local-first apps: it streams a Postgres database into SQLite on your users' devices. Apps read and write a local database, work offline, and the engine keeps every client consistent with the server using sync rules you define.

The upstream project asks you to supply a replication-ready Postgres, a second database for bucket storage, a publication, a JWT key set, an API token and a YAML config before the service will start. Most hosting attempts fail on the first one: the source database needs `wal_level=logical`, and the service refuses to run without it.

This template deploys two services with all of that already wired:

- **`postgres`** (`postgres:19-alpine`) runs with `wal_level=logical`, a volume at `/var/lib/postgresql`, a `powersync_storage` database for bucket storage, a demo `lists` table and a `powersync` publication.
- **`powersync`** (`journeyapps/powersync-service:1`, the rolling tag for the PowerSync service 1.x line, so redeploys pick up each new 1.x release and never a new major) is the sync service. It is the only service with a public URL. Its config is generated at boot from variables: the database password is shared with Postgres, the JWT signing key (`PS_JWKS_KEY`) and the admin API token (`PS_API_TOKEN`) are generated per deploy, and a global bucket syncs the `lists` table.

Verified on a live deploy: `/probes/liveness` and `/probes/readiness` return 200, the diagnostics API reports the connection `connected: true`, initial replication done, and `public.lists` replicating with zero lag.

### Agent contract

- Public URL: `https://` plus the `powersync` service's `RAILWAY_PUBLIC_DOMAIN`. Clients sync over `POST /sync/stream`; the admin API is under `/api/admin/v1/`.
- Private URL: `http://powersync.railway.internal:8080`
- Credentials: `PS_API_TOKEN` (admin API) and `PS_JWKS_KEY` (signing key for client JWTs) on the `powersync` service; `POSTGRES_PASSWORD` on the `postgres` service, reachable from the private network at `PS_PG_HOST` on port 5432.
- Auth: the admin API takes `Authorization: Bearer PS_API_TOKEN`. A sync client sends `Authorization: Token JWT`, where JWT is an HS256 token with header `kid` set to `powersync-dev`, claim `aud` set to `powersync`, a `sub` and an `exp`, signed with the key you get by base64url-decoding `PS_JWKS_KEY`. Anything else gets a 401.
- Health: `GET /probes/liveness` and `GET /probes/readiness` return 200 (the deploy healthcheck is `/probes/liveness`).

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:19-alpine` | Database |
| powersync | `journeyapps/powersync-service:1` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `NODE_OPTIONS` | powersync | --max-old-space-size=1000 |
| `PS_API_TOKEN` | powersync | (secret) |
| `PS_PG_PASSWORD` | powersync | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p /docker-entrypoint-initdb.d; cat > /docker-entrypoint-initdb.d/10-powersync.sql <<'\''SQL'\''
CREATE DATABASE powersync_storage;
CREATE TABLE lists (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), name text NOT NULL, created_at timestamptz NOT NULL DEFAULT now());
INSERT INTO lists (name) VALUES ('\''Welcome to PowerSync'\'');
CREATE PUBLICATION powersync FOR ALL TABLES;
SQL
export POSTGRES_USER=postgres POSTGRES_DB=powersync; exec docker-entrypoint.sh postgres -c wal_level=logical -c max_wal_senders=4 -c max_replication_slots=4'`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'H="$PS_PG_HOST"; P="$PS_PG_PASSWORD"
CFG=$(cat <<YAML
telemetry:
  disable_telemetry_sharing: true
replication:
  connections:
    - type: postgresql
      uri: postgresql://postgres:$P@$H:5432/powersync
      sslmode: disable
storage:
  type: postgresql
  uri: postgresql://postgres:$P@$H:5432/powersync_storage
  sslmode: disable
port: ${PORT:-8080}
sync_rules:
  content: |
    bucket_definitions:
      global:
        data:
          - SELECT * FROM lists
client_auth:
  jwks:
    keys:
      - kty: oct
        alg: HS256
        kid: powersync-dev
        k: $PS_JWKS_KEY
  audience: ["powersync"]
api:
  tokens:
    - $PS_API_TOKEN
YAML
)
export POWERSYNC_CONFIG_B64=$(printf '\''%s\n'\'' "$CFG" | base64 -w0)
until node -e "require('\''net'\'').connect(5432,process.env.PS_PG_HOST).on('\''connect'\'',()=>process.exit(0)).on('\''error'\'',()=>process.exit(1))"; do echo "[railway] waiting for postgres"; sleep 3; done
sleep 8
exec node service/lib/entry.js start -r unified'`
- **Healthcheck:** `/probes/liveness`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage

[View on Railway →](https://railway.com/deploy/powersync-or-just-updated-postgres-sync-)
