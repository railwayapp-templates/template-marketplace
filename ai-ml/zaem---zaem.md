# Deploy zaem on Railway

Sync Claude Code sessions across machines and teammates, E2E encrypted

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zaem)

## About

Zäm syncs Claude Code and Grok Build sessions, so you can continue one on another computer or hand it to a teammate from exactly where it stopped. Sessions are encrypted on your devices before they leave them. The server stores only ciphertext.

This template runs the Zäm server with everything it needs: Postgres for organizations, users and devices, ScyllaDB for session data, NATS for live updates, and a Storage Bucket for encrypted workspace checkpoints. People sign in through your own identity provider (Google, Microsoft Entra, Okta, Keycloak or any OIDC provider).

Before deploying, create an OIDC web app at your identity provider and register `https:///auth/callback` as its redirect URI. Then fill in your organization name, the provider's issuer URL, the client ID and secret, and the email domains allowed to join. The first start takes a few minutes while ScyllaDB initializes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Zaem | `ghcr.io/zaem-ai/zaem-server:latest` | Web service |
| Nats | `nats:2.15.2` | Database |
| Scylla | `scylladb/scylla:2026.3.4` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Zaem | 8740 | Port Railway routes public traffic to. Must match the port in ZAEM_LISTEN. |
| `ZAEM_BUS` | Zaem | nats | Message bus for live updates between devices. nats uses the NATS service. |
| `ZAEM_BLOBS` | Zaem | s3 | Storage for encrypted workspace checkpoints. s3 uses the Railway Storage Bucket. |
| `ZAEM_STORE` | Zaem | scylla | Session store. scylla keeps encrypted session data in the ScyllaDB service. |
| `ZAEM_LISTEN` | Zaem | [::]:8740 | Address and port the server listens on. [::] accepts both IPv6 and IPv4. |
| `ZAEM_CONTROL` | Zaem | postgres | Control-plane store for organizations, users and devices. postgres is required for sign-in. |
| `ZAEM_NATS_URL` | Zaem | - | Private address of the NATS service. |
| `ZAEM_S3_BUCKET` | Zaem | - | Name of the Storage Bucket. |
| `ZAEM_S3_REGION` | Zaem | - | Region of the Storage Bucket. |
| `ZAEM_LOG_FORMAT` | Zaem | json | Log output format. json gives structured logs in Railway's log viewer. |
| `ZAEM_PUBLIC_URL` | Zaem | - | The server's public base URL. Devices and console sign-ins depend on it. Update it if you add a custom domain. |
| `ZAEM_S3_ENDPOINT` | Zaem | - | S3 endpoint of the Storage Bucket. |
| `AWS_ACCESS_KEY_ID` | Zaem | - | Access key of the Storage Bucket. |
| `ZAEM_DATABASE_URL` | Zaem | - | Connection string of the Postgres service. |
| `ZAEM_SCYLLA_NODES` | Zaem | - | Private address of the ScyllaDB service. |
| `ZAEM_TOKEN_SECRET` | Zaem | (secret) | Generated secret that signs device access tokens. Changing it signs every device out once; devices sign back in automatically. |
| `AWS_SECRET_ACCESS_KEY` | Zaem | (secret) | Secret key of the Storage Bucket. |
| `ZAEM_S3_VIRTUAL_HOSTED` | Zaem | true | Bucket addressing style. true for virtual-hosted, false if the bucket's Credentials tab says path style. |
| `ZAEM_STARTUP_WAIT_SECS` | Zaem | 600 | Seconds to wait for Postgres, ScyllaDB and NATS at startup. ScyllaDB's first boot takes a few minutes. |
| `ZAEM_BOOTSTRAP_ORG_NAME` | Zaem | - | Your organization's display name, for example "Acme". It is used only on the first start to create the organization; rename it later in the console. Max 80 characters. |
| `ZAEM_TRUST_FORWARDED_FOR` | Zaem | true | Takes client IPs from Railway's proxy header, for rate limits and audit logs. |
| `ZAEM_BOOTSTRAP_OIDC_ISSUER` | Zaem | - | The issuer URL of your identity provider, for example https://accounts.google.com, https://login.microsoftonline.com/<tenant-id>/v2.0, or your Okta or Keycloak realm URL. Register https://<your Railway domain>/auth/callback as the redirect URI there. |
| `ZAEM_BOOTSTRAP_EMAIL_DOMAINS` | Zaem | - | The email domains allowed to sign in, comma-separated, for example acme.com,acme.ch. People from these domains join your organization when they first sign in, and the first person becomes the owner. |
| `ZAEM_BOOTSTRAP_OIDC_CLIENT_ID` | Zaem | - | The client ID (application ID) of the OIDC web app you registered with your identity provider. |
| `ZAEM_SCYLLA_PIN_CONTACT_POINT` | Zaem | true | Connects to ScyllaDB only through its private address, as a single node needs. |
| `ZAEM_SCYLLA_CREATE_KEYSPACE_RF` | Zaem | 1 | Creates the keyspace on first start with this replication factor. Keep it at 1 for the single ScyllaDB node. |
| `ZAEM_BOOTSTRAP_OIDC_CLIENT_SECRET` | Zaem | (secret) | The client secret of that OIDC web app. Keep this variable set, because every sign-in uses it. Zäm stores only the variable's name, never the secret itself. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/nats-server -js -sd /data --addr ::`
- **Volume:** `/data`
- **Start command:** `/docker-entrypoint.py --smp 1 --reserve-memory 256M --overprovisioned 1 --developer-mode 1 --rpc-address :: --broadcast-rpc-address 127.0.0.1 --enable-ipv6-dns-lookup 1`
- **Volume:** `/var/lib/scylla`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/zaem)
