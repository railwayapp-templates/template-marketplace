# Deploy Sure (w/ admin login) on Railway

Personal finance app with your own admin login and invite-only sign-up.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sure-w-admin-login)

## About

Sure is a self-hosted personal finance app for your household's accounts, budgets and net worth. Here you sign in with the account from the deploy form, sign-up is invite-only, and files stay in a private bucket through redeploys.

![Sure's finance dashboard linked to background jobs, encrypted accounts and stored files](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@4d08c13/sure/banner.png)

Sure 0.7.6 runs with its Worker, Postgres, Redis and a Storage bucket; encryption keys are generated per deploy. Sign in at your Sure URL with the deploy form's email and password, then invite your household from Settings. For exchange rates and stock prices, add a free Twelve Data key in Settings, Self-Hosting.

![The Sure dashboard](https://cdn.jsdelivr.net/gh/we-promise/sure@v0.7.6/docs/screenshots/dashboard-dark.webp)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Worker | `ghcr.io/we-promise/sure:0.7.6` | Worker |
| Sure | `ghcr.io/we-promise/sure:0.7.6` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `SELF_HOSTED` | Worker | true | - |
| `POSTGRES_USER` | Worker | (secret) | - |
| `SMTP_PASSWORD` | Worker | (secret) | - |
| `SMTP_USERNAME` | Worker | (secret) | - |
| `SECRET_KEY_BASE` | Worker | (secret) | - |
| `POSTGRES_PASSWORD` | Worker | (secret) | - |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Worker | (secret) | - |
| `PORT` | Sure | 3000 | - |
| `SMTP_PORT` | Sure | 465 | SMTP port: 465 (TLS). For 587 also set SMTP_TLS_ENABLED to false. |
| `ADMIN_EMAIL` | Sure | - | Your email. You sign in to Sure with it as the instance admin. |
| `SELF_HOSTED` | Sure | true | - |
| `EMAIL_SENDER` | Sure | - | From address for Sure's emails, e.g. your Gmail address. |
| `SMTP_ADDRESS` | Sure | - | Optional, for password-reset and report emails: your SMTP server, e.g. smtp.gmail.com with a Google app password. Email over SMTP works on Railway Pro only (Free, Trial and Hobby block it). |
| `POSTGRES_USER` | Sure | (secret) | - |
| `SMTP_PASSWORD` | Sure | (secret) | SMTP password, e.g. a Google app password (myaccount.google.com/apppasswords). |
| `SMTP_USERNAME` | Sure | (secret) | SMTP user, e.g. your Gmail address. |
| `ADMIN_PASSWORD` | Sure | (secret) | Your password, at least 8 characters; Sure asks for upper and lower case, a number and a symbol. Used once to create your account; change it later in Sure's settings. |
| `SECRET_KEY_BASE` | Sure | (secret) | Rails secret: signs sessions and encrypts saved settings. Keep it. |
| `ONBOARDING_STATE` | Sure | invite_only | Who can sign up: invite_only (people you invite from Settings, or with an invite code), closed (nobody) or open (anyone with the URL). Settings, Self-Hosting can change it later. |
| `SMTP_TLS_ENABLED` | Sure | true | true for port 465 (TLS from the start), false for 587. |
| `POSTGRES_PASSWORD` | Sure | (secret) | - |
| `ACTIVE_STORAGE_SERVICE` | Sure | generic_s3 | - |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Sure | (secret) | - |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Sure | - | Encrypts bank tokens, API keys and personal data in Postgres. Keep it: a new value makes them unreadable. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Sure | - | Encrypts bank tokens, API keys and personal data in Postgres. Keep it: a new value makes them unreadable. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Sure | - | Encrypts bank tokens, API keys and personal data in Postgres. Keep it: a new value makes them unreadable. |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/rails/bin/docker-entrypoint bundle exec sidekiq`
- **Start command:** `/bin/bash -c "./bin/rails db:prepare || exit 1; echo IyBDcmVhdGVzIFN1cmUncyBmaXJzdCB1c2VyIGZyb20gdGhlIGRlcGxveSBmb3JtIChBRE1JTl9FTUFJTCwgQURNSU5fUEFTU1dPUkQpLCB0aGUgd2F5IFN1cmUncyBvd24KIyBzaWduLXVwIGRvZXMgaXQ6IGEgbmV3IGZhbWlseSwgYW5kIHRoZSBzdXBlcl9hZG1pbiByb2xlIGZvciB0aGUgaW5zdGFuY2UncyBmaXJzdCB1c2VyLgojIFJ1bnMgd2l0aCBgYmluL3JhaWxzIHJ1bm5lcmAgYmVmb3JlIHRoZSB3ZWIgc2VydmVyIHN0YXJ0cywgb24gZXZlcnkgYm9vdDsgaXQgZG9lcyBub3RoaW5nIG9uY2UgYQojIHVzZXIgZXhpc3RzLiBJdCBuZXZlciBzdG9wcyB0aGUgYm9vdDogYSBwcm9ibGVtIGlzIGxvZ2dlZCB3aXRoIHRoZSBmaXgsIGFuZCB0aGUgc2VydmVyIHN0YXJ0cyBhbnl3YXkuCnRhZyA9ICJbcmFpbHdheS1hZG1pbl0iCmJlZ2luCiAgZW1haWwgPSBFTlZbIkFETUlOX0VNQUlMIl0udG9fcy5zdHJpcC5kb3duY2FzZQogIHBhc3N3b3JkID0gRU5WWyJBRE1JTl9QQVNTV09SRCJdLnRvX3MKCiAgaWYgVXNlci5leGlzdHM/CiAgICBwdXRzICIje3RhZ30gU3VyZSBhbHJlYWR5IGhhcyB1c2VyczsgQURNSU5fRU1BSUwgYW5kIEFETUlOX1BBU1NXT1JEIGFyZSBub3QgdXNlZCBhZ2Fpbi4gQ2hhbmdlIHlvdXIgcGFzc3dvcmQgaW4gU3VyZSdzIHNldHRpbmdzLiIKICBlbHNpZiBlbWFpbC5lbXB0eT8gfHwgcGFzc3dvcmQuZW1wdHk/CiAgICBwdXRzICIje3RhZ30gTm8gYWRtaW4gY3JlYXRlZDogQURNSU5fRU1BSUwgb3IgQURNSU5fUEFTU1dPUkQgaXMgZW1wdHkuIFNldCBib3RoIG9uIHRoZSBTdXJlIHNlcnZpY2UgKFZhcmlhYmxlcyB0YWIpOyBpdCByZWRlcGxveXMgYW5kIGNyZWF0ZXMgdGhlIGFkbWluLiIKICBlbHNlCiAgICBjcmVhdGVkID0gZmFsc2UKICAgIEFjdGl2ZVJlY29yZDo6QmFzZS50cmFuc2FjdGlvbiBkbwogICAgICBVc2VyLmxvY2tfZmlyc3RfdXNlcl9yb2xlIQogICAgICByYWlzZSBBY3RpdmVSZWNvcmQ6OlJvbGxiYWNrIGlmIFVzZXIuZXhpc3RzPwoKICAgICAgdXNlciA9IFVzZXIubmV3KGVtYWlsOiBlbWFpbCwgcGFzc3dvcmQ6IHBhc3N3b3JkLCBwYXNzd29yZF9jb25maXJtYXRpb246IHBhc3N3b3JkLAogICAgICAgICAgICAgICAgICAgICAgZmFtaWx5OiBGYW1pbHkubmV3LCByb2xlOiBVc2VyLnJvbGVfZm9yX25ld19mYW1pbHlfY3JlYXRvcikKICAgICAgaWYgdXNlci5zYXZlCiAgICAgICAgY3JlYXRlZCA9IHRydWUKICAgICAgZWxzZQogICAgICAgIHB1dHMgIiN7dGFnfSBObyBhZG1pbiBjcmVhdGVkOiAje3VzZXIuZXJyb3JzLmZ1bGxfbWVzc2FnZXMuam9pbignOyAnKX0uIEZpeCBBRE1JTl9FTUFJTCBvciBBRE1JTl9QQVNTV09SRCBvbiB0aGUgU3VyZSBzZXJ2aWNlIChWYXJpYWJsZXMgdGFiKTsgaXQgcmVkZXBsb3lzIGFuZCB0cmllcyBhZ2Fpbi4iCiAgICAgICAgcmFpc2UgQWN0aXZlUmVjb3JkOjpSb2xsYmFjawogICAgICBlbmQKICAgIGVuZAoKICAgIGlmIGNyZWF0ZWQKICAgICAgcHV0cyAiI3t0YWd9IEFkbWluIGNyZWF0ZWQ6IHNpZ24gaW4gYXMgI3tlbWFpbH0gd2l0aCB0aGUgcGFzc3dvcmQgZnJvbSB0aGUgZGVwbG95IGZvcm0uIFNpZ24tdXAgaXMgaW52aXRlLW9ubHkgKE9OQk9BUkRJTkdfU1RBVEU9aW52aXRlX29ubHkpOiBhZGQgeW91ciBob3VzZWhvbGQgZnJvbSBTZXR0aW5ncy4iCiAgICAgIHdlYWsgPSBbXQogICAgICB3ZWFrIDw8ICJ1cHBlciBhbmQgbG93ZXIgY2FzZSBsZXR0ZXJzIiB1bmxlc3MgcGFzc3dvcmQubWF0Y2g/KC9bQS1aXS8pICYmIHBhc3N3b3JkLm1hdGNoPygvW2Etel0vKQogICAgICB3ZWFrIDw8ICJhIG51bWJlciIgdW5sZXNzIHBhc3N3b3JkLm1hdGNoPygvXGQvKQogICAgICB3ZWFrIDw8ICJhIHN5bWJvbCIgdW5sZXNzIHBhc3N3b3JkLm1hdGNoPygvWyFAIyQlXiYqKCksLj8iOnt9fDw+XS8pCiAgICAgIHB1dHMgIiN7dGFnfSBOb3RlOiB0aGUgcGFzc3dvcmQgbGFja3MgI3t3ZWFrLmpvaW4oJywgJyl9LCB3aGljaCBTdXJlJ3Mgb3duIHNpZ24tdXAgYXNrcyBmb3IuIENvbnNpZGVyIGEgc3Ryb25nZXIgb25lIGluIFN1cmUncyBzZXR0aW5ncy4iIGlmIHdlYWsuYW55PwogICAgZW5kCiAgZW5kCnJlc2N1ZSA9PiBlCiAgcHV0cyAiI3t0YWd9IEFkbWluIHNldHVwIGZhaWxlZCAoI3tlLmNsYXNzfTogI3tlLm1lc3NhZ2V9KS4gU3VyZSBzdGFydHMgYW55d2F5OyByZWRlcGxveSB0aGUgU3VyZSBzZXJ2aWNlIHRvIHRyeSBhZ2Fpbi4iCmVuZAo= | base64 -d > /tmp/railway-admin.rb; ./bin/rails runner /tmp/railway-admin.rb; exec /rails/bin/docker-entrypoint bin/rails server"`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/sure-w-admin-login)
