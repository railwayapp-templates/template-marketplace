# Deploy SQLBot Text-to-SQL + Postgres on Railway

Text to SQL chat over your databases, with Postgres and a secret admin

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sqlbot-text-to-sql-postgres)

## About

SQLBot is an open source Text-to-SQL system from FIT2CLOUD, the team behind DataEase. Connect your databases, teach it your business terms, and ask questions in plain language: SQLBot writes the SQL, runs it read only and returns results and charts.

This template runs the official `dataease/sqlbot:v1.10.4` image next to a `pgvector/pgvector:pg17` Postgres on Railway's private network. Upstream bundles Postgres inside the app container; here a small start script points SQLBot at the separate Postgres, runs migrations, and replaces the well known default admin password (`SQLBot@123456`) with a generated one before the server accepts a single login. SQLBot refuses to start if that password is missing. A local embedding model ships in the image, so no API key is needed to boot; you add an LLM in the UI when you are ready to ask questions.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SQLBot | `dataease/sqlbot:v1.10.4` | Web service |
| Postgres | `pgvector/pgvector:pg17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | SQLBot | UTC | Container time zone (the image defaults to Asia/Shanghai). |
| `PORT` | SQLBot | 8000 | SQLBot web/API listen port. The start command runs uvicorn on $PORT and Railway probes $PORT, so keep them equal. |
| `LOG_LEVEL` | SQLBot | INFO | DEBUG, INFO, WARNING or ERROR. |
| `CACHE_TYPE` | SQLBot | memory | Cache backend: memory (single instance) or redis (set CACHE_REDIS_URL). |
| `SECRET_KEY` | SQLBot | (secret) | Signs login JWTs and encrypts stored model API keys. Set once and never rotate, or saved model keys become unreadable. |
| `DEFAULT_PWD` | SQLBot | - | Initial password given to users the admin creates in the UI (upstream default SQLBot@123456). Generated so new accounts are not claimable. |
| `POSTGRES_DB` | SQLBot | - | Postgres database for SQLBot metadata, chats and embeddings. |
| `PROJECT_NAME` | SQLBot | SQLBot | Application name. |
| `POSTGRES_PORT` | SQLBot | 5432 | Postgres port. |
| `POSTGRES_USER` | SQLBot | (secret) | Postgres user (superuser: migrations run CREATE EXTENSION vector). |
| `MCP_IMAGE_PATH` | SQLBot | /opt/sqlbot/data/images | Where generated chart images are written, kept on the volume. |
| `POSTGRES_SERVER` | SQLBot | - | Postgres host on the private network. |
| `POSTGRES_PASSWORD` | SQLBot | (secret) | Postgres password. |
| `BACKEND_CORS_ORIGINS` | SQLBot | - | Comma separated allowed CORS origins. Add the sites that embed the SQLBot assistant. |
| `SQLBOT_ADMIN_PASSWORD` | SQLBot | (secret) | Password for the built in admin account (username: admin). Upstream seeds the public default SQLBot@123456; the start command replaces it with this value on first boot. Changing it later in the UI wins; editing this variable afterwards does not reset it. |
| `POSTGRES_DB` | Postgres | sqlbot | Database name. |
| `DATABASE_URL` | Postgres | - | Private network connection string (includes the port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (SQLBot migrations run CREATE EXTENSION vector). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql, GUI clients and backups). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private network connection string (same as DATABASE_URL). |

## Configuration

- **Start command:** `sh -c 'echo c2V0IC1lCmNkIC9vcHQvc3FsYm90L2FwcApta2RpciAtcCAvb3B0L3NxbGJvdC9kYXRhL2V4Y2VsIC9vcHQvc3FsYm90L2RhdGEvZmlsZSAvb3B0L3NxbGJvdC9kYXRhL2ltYWdlcyAvb3B0L3NxbGJvdC9nMi1zc3IvbG9ncwppZiBbIC16ICIkU1FMQk9UX0FETUlOX1BBU1NXT1JEIiBdOyB0aGVuCiAgZWNobyAiU1FMQk9UX0FETUlOX1BBU1NXT1JEIGlzIGVtcHR5OiByZWZ1c2luZyB0byBzdGFydCB3aXRoIHRoZSBwdWJsaWMgZGVmYXVsdCBhZG1pbiBwYXNzd29yZC4iID4mMgogIGV4aXQgMQpmaQp3YWl0ZWQ9MAp1bnRpbCBwZ19pc3JlYWR5IC1oICIkUE9TVEdSRVNfU0VSVkVSIiAtcCAiJFBPU1RHUkVTX1BPUlQiIC1VICIkUE9TVEdSRVNfVVNFUiIgLXE7IGRvCiAgaWYgWyAiJHdhaXRlZCIgLWdlIDE4MCBdOyB0aGVuCiAgICBlY2hvICJQb3N0Z3JlcyBhdCAkUE9TVEdSRVNfU0VSVkVSOiRQT1NUR1JFU19QT1JUIG5vdCByZWFkeSBhZnRlciAxODBzIiA+JjIKICAgIGV4aXQgMQogIGZpCiAgc2xlZXAgMgogIHdhaXRlZD0kKCh3YWl0ZWQgKyAyKSkKZG9uZQplY2hvICJSYWlsd2F5IGJvb3RzdHJhcDogUG9zdGdyZXMgcmVhZHkgYWZ0ZXIgJHt3YWl0ZWR9cywgcnVubmluZyBtaWdyYXRpb25zIgpweXRob24gLSA8PCdQWScKaW1wb3J0IG9zCmltcG9ydCBzcWxib3RfeHBhY2sgICMgbm9xYTogRjQwMSAgdXBzdHJlYW0gaW1wb3J0cyB0aGUgd2hlZWwgYmVmb3JlIGFueSBhcHAgbW9kdWxlCmZyb20gYWxlbWJpYyBpbXBvcnQgY29tbWFuZApmcm9tIGFsZW1iaWMuY29uZmlnIGltcG9ydCBDb25maWcKZnJvbSBzcWxhbGNoZW15IGltcG9ydCBjcmVhdGVfZW5naW5lLCB0ZXh0CmZyb20gY29tbW9uLmNvcmUuY29uZmlnIGltcG9ydCBzZXR0aW5ncwpmcm9tIGNvbW1vbi5jb3JlLnBhc3N3b3JkcyBpbXBvcnQgaGFzaF9wYXNzd29yZCwgdmVyaWZ5X3Bhc3N3b3JkCgpjb21tYW5kLnVwZ3JhZGUoQ29uZmlnKCJhbGVtYmljLmluaSIpLCAiaGVhZCIpCmVuZ2luZSA9IGNyZWF0ZV9lbmdpbmUoc3RyKHNldHRpbmdzLlNRTEFMQ0hFTVlfREFUQUJBU0VfVVJJKSkKd2l0aCBlbmdpbmUuYmVnaW4oKSBhcyBjb25uOgogICAgc3RvcmVkID0gY29ubi5leGVjdXRlKHRleHQoIlNFTEVDVCBwYXNzd29yZCBGUk9NIHN5c191c2VyIFdIRVJFIGlkID0gMSIpKS5zY2FsYXIoKQogICAgaWYgc3RvcmVkIGlzIG5vdCBOb25lIGFuZCB2ZXJpZnlfcGFzc3dvcmQoIlNRTEJvdEAxMjM0NTYiLCBzdG9yZWQpOgogICAgICAgIGNvbm4uZXhlY3V0ZSgKICAgICAgICAgICAgdGV4dCgiVVBEQVRFIHN5c191c2VyIFNFVCBwYXNzd29yZCA9IDpwIFdIRVJFIGlkID0gMSIpLAogICAgICAgICAgICB7InAiOiBoYXNoX3Bhc3N3b3JkKG9zLmVudmlyb25bIlNRTEJPVF9BRE1JTl9QQVNTV09SRCJdKX0sCiAgICAgICAgKQogICAgICAgIHByaW50KCJSYWlsd2F5IGJvb3RzdHJhcDogYWRtaW4gcGFzc3dvcmQgc2V0IGZyb20gU1FMQk9UX0FETUlOX1BBU1NXT1JEIikKICAgIGVsc2U6CiAgICAgICAgcHJpbnQoIlJhaWx3YXkgYm9vdHN0cmFwOiBhZG1pbiBwYXNzd29yZCBpcyBub3QgdGhlIHVwc3RyZWFtIGRlZmF1bHQsIGxlYXZpbmcgaXQgdW5jaGFuZ2VkIikKZW5naW5lLmRpc3Bvc2UoKQpQWQovdXNyL2Jpbi9zdXBlcnZpc29yZCAtYyAvZXRjL3N1cGVydmlzb3Ivc3VwZXJ2aXNvcmQuY29uZiAmCmV4ZWMgdXZpY29ybiBtYWluOmFwcCAtLWhvc3QgMC4wLjAuMCAtLXBvcnQgIiR7UE9SVDotODAwMH0iIC0td29ya2VycyAxIC0tcHJveHktaGVhZGVycyAtLWZvcndhcmRlZC1hbGxvdy1pcHM9JyonCg== | base64 -d > /tmp/railway-start.sh && exec sh /tmp/railway-start.sh'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/sqlbot/data`
- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sqlbot-text-to-sql-postgres)
