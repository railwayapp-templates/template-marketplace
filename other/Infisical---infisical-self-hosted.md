# Deploy Infisical on Railway

Self-hosted Infisical: team secrets manager. Doppler & Vault alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/infisical-self-hosted)

## About

![Infisical secrets management dashboard showing projects and environments](https://raw.githubusercontent.com/Infisical/infisical/main/img/infisical_github_repo4.png)

Infisical is the open-source secrets manager with **29,000+ GitHub stars**: one place to store, sync and inject API keys, database credentials and environment variables across every app and environment. Infisical Cloud Pro costs $20 per identity per month and Doppler Team $21 per user — self-host Infisical on Railway for ~$8–15/month with unlimited users and machine identities, and keep every secret in a database you control.

---

Secrets are the one thing you can't afford to leak, which is why many teams want them on infrastructure they own. Running Infisical yourself means PostgreSQL, Redis, TLS, an encryption key that must never change, and a public URL the CLI and SDKs can reach — usually a Docker Compose stack, a reverse proxy and certificates to look after.

On Railway, Infisical gets an HTTPS domain, `SITE_URL` points at it automatically, `ENCRYPTION_KEY` and `AUTH_SECRET` are generated at deploy time, and Postgres and Redis connection strings are injected for you.

**Outgoing email needs the Railway Pro plan.** Infisical sends invites, login alerts and email-based MFA over SMTP, and Railway blocks outbound SMTP on the Hobby plan. Without SMTP, sign-up and login still work, but email MFA, project invites by email and login alerts are off.

Typical cost: **~$8–15/month** on Railway, with no per-user or per-secret fees. Infisical Cloud Pro is $20 per identity per month (billed annually) and AWS Secrets Manager charges $0.40 per secret per month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| infisical/infisical:latest-postgres | `infisical/infisical:latest-postgres` | Database |
| Redis | `redis:8.2.1` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SITE_URL` | infisical/infisical:latest-postgres | - | Public URL of Infisical, used for links, CORS and the CLI. |
| `REDIS_URL` | infisical/infisical:latest-postgres | - | Redis connection string from the Redis service. Required to start. |
| `SMTP_HOST` | infisical/infisical:latest-postgres | - | SMTP server hostname for outgoing email. Requires Railway Pro. |
| `SMTP_PORT` | infisical/infisical:latest-postgres | - | SMTP server port (usually 587). |
| `AUTH_SECRET` | infisical/infisical:latest-postgres | (secret) | Secret that signs login sessions and tokens. Changing it logs everyone out. |
| `SMTP_SECURE` | infisical/infisical:latest-postgres | - | Use TLS for the SMTP connection (true/false). |
| `SMTP_PASSWORD` | infisical/infisical:latest-postgres | (secret) | Password for the SMTP server. |
| `SMTP_USERNAME` | infisical/infisical:latest-postgres | (secret) | Username for the SMTP server. |
| `ENCRYPTION_KEY` | infisical/infisical:latest-postgres | - | Encrypts every stored secret. Never change it after first deploy. |
| `SMTP_FROM_NAME` | infisical/infisical:latest-postgres | - | Sender name on outgoing emails. |
| `DB_CONNECTION_URI` | infisical/infisical:latest-postgres | - | PostgreSQL connection string from the Postgres service. |
| `SMTP_FROM_ADDRESS` | infisical/infisical:latest-postgres | - | Sender email address on outgoing emails. |
| `REDISHOST` | Redis | - | Private hostname of Redis on Railway's internal network. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis ACL username. |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect this name. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated at deploy time. |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/infisical-self-hosted)
