# Deploy Sure (w/ admin login) on Railway

Personal finance app with your own admin login and invite-only sign-up.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sure-w-admin-login)

## About

Sure is a self-hosted personal finance app for your household's accounts, budgets and net worth. Here you sign in with the account from the deploy form, sign-up is invite-only, and files stay in a private bucket through redeploys.

![Sure's finance dashboard linked to background jobs, encrypted accounts and stored files](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@4d08c13/sure/banner.png)

Sure 2026.11.30 runs with its Worker, Postgres, Redis and a Storage bucket; encryption keys are generated per deploy. Sign in at your Sure URL with the deploy form's email and password, then invite your household from Settings. For exchange rates and stock prices, add a free Twelve Data key in Settings, Self-Hosting.

![The Sure dashboard](https://cdn.jsdelivr.net/gh/we-promise/sure@v2026.11.30/docs/screenshots/dashboard-dark.webp)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Worker | `ghcr.io/we-promise/sure:2026.11.30` | Worker |
| Sure | `ghcr.io/we-promise/sure:2026.11.30` | Web service |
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
| `POSTHOG_FEEDBACK_ENABLED` | Sure | false | Sure's anonymous usage reports: a daily ping per user (with their IP address) and per background job, plus preview-survey answers, sent to Sure's developers through PostHog. false keeps them off; true helps Sure improve. |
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
- **Start command:** `/bin/bash -c "./bin/rails db:prepare || exit 1; echo IyBDcmVhdGVzIFN1cmUncyBmaXJzdCB1c2VyIGZyb20gdGhlIGRlcGxveSBmb3JtIChBRE1JTl9FTUFJTCwgQURNSU5fUEFTU1dPUkQpLCB0aGUgd2F5IFN1cmUncyBvd24KIyBzaWduLXVwIGRvZXMgaXQ6IGEgbmV3IGZhbWlseSwgYW5kIHRoZSBzdXBlcl9hZG1pbiByb2xlIGZvciB0aGUgaW5zdGFuY2UncyBmaXJzdCB1c2VyLgojIFJ1bnMgd2l0aCBgYmluL3JhaWxzIHJ1bm5lcmAgYmVmb3JlIHRoZSB3ZWIgc2VydmVyIHN0YXJ0cywgb24gZXZlcnkgYm9vdDsgaXQgZG9lcyBub3RoaW5nIG9uY2UgYQojIHVzZXIgZXhpc3RzLiBJdCBuZXZlciBzdG9wcyB0aGUgYm9vdDogYSBwcm9ibGVtIGlzIGxvZ2dlZCB3aXRoIHRoZSBmaXgsIGFuZCB0aGUgc2VydmVyIHN0YXJ0cyBhbnl3YXkuCnRhZyA9ICJbcmFpbHdheS1hZG1pbl0iCgojIEEgbmV3IGRhdGFiYXNlIChubyB1c2VycyB5ZXQ6IGEgdGVtcGxhdGUncyBmaXJzdCBib290LCBiZWZvcmUgdGhlIFdvcmtlciBzdGFydHMpIGdldHMgU3VyZSdzIGVuY3J5cHRpb24KIyBiYWNrZmlsbCBvbmNlLCBhcyBTdXJlJ3MgYm9vdCB3YXJuaW5nIGFza3MuIFdpdGggbm90aGluZyB0byBjb252ZXJ0IGl0IG9ubHkgcmVjb3JkcyB0aGF0IHRoZSBiYWNrZmlsbCByYW4sCiMgd2hpY2ggdHVybnMgb2ZmIHRoZSBmYWxsYmFjayB0aGF0IGFjY2VwdHMgdW5lbmNyeXB0ZWQgdmFsdWVzIGluIGVuY3J5cHRlZCBjb2x1bW5zLiBBIGRhdGFiYXNlIHRoYXQgYWxyZWFkeQojIGhvbGRzIGRhdGEgaXMgbGVmdCBhbG9uZTogU3VyZSdzIGd1aWRlIGFza3MgZm9yIGEgYmFja3VwLCBhIHN0b3BwZWQgYXBwIGFuZCBhIGRyeSBydW4gZmlyc3QuCmJlZ2luCiAgaWYgIVVzZXIuZXhpc3RzPyAmJiBPYmplY3QuY29uc3RfZGVmaW5lZD8oOkFjdGl2ZVJlY29yZEVuY3J5cHRpb25Db25maWcpICYmCiAgICAgQWN0aXZlUmVjb3JkRW5jcnlwdGlvbkNvbmZpZy5yZXNwb25kX3RvPyg6YmFja2ZpbGxfY29tcGxldGVkPykgJiYKICAgICBVc2VyLnJlc3BvbmRfdG8/KDplbmNyeXB0aW9uX3JlYWR5PykgJiYgVXNlci5lbmNyeXB0aW9uX3JlYWR5PyAmJgogICAgICFBY3RpdmVSZWNvcmRFbmNyeXB0aW9uQ29uZmlnLmJhY2tmaWxsX2NvbXBsZXRlZD8KICAgIHJlcXVpcmUgInJha2UiCiAgICBSYWlscy5hcHBsaWNhdGlvbi5sb2FkX3Rhc2tzCiAgICBpZiBSYWtlOjpUYXNrLnRhc2tfZGVmaW5lZD8oInNlY3VyaXR5OmJhY2tmaWxsX2VuY3J5cHRpb24iKQogICAgICBiZWdpbgogICAgICAgIFJha2U6OlRhc2tbInNlY3VyaXR5OmJhY2tmaWxsX2VuY3J5cHRpb24iXS5pbnZva2UoIjEwMCIsICIwIikKICAgICAgcmVzY3VlIFN5c3RlbUV4aXQKICAgICAgICAjIFRoZSB0YXNrIGV4aXRzIDEgd2hlbiBhIHJvdyBmYWlsczsgaXRzIHJlcG9ydCBpcyBhYm92ZSwgYW5kIHRoZSBib290IGdvZXMgb24uCiAgICAgIGVuZAogICAgICBkb25lID0gQWN0aXZlUmVjb3JkRW5jcnlwdGlvbkNvbmZpZy5iYWNrZmlsbF9jb21wbGV0ZWQ/CiAgICAgIHB1dHMgIiN7dGFnfSBFbmNyeXB0aW9uIGJhY2tmaWxsIG9uIHRoZSBuZXcgZGF0YWJhc2U6ICN7ZG9uZSA/ICdkb25lJyA6ICdub3QgY29tcGxldGVkIChyZXBvcnQgYWJvdmUpOyBTdXJlIGtlZXBzIGl0cyBmYWxsYmFjayd9LiIKICAgIGVuZAogIGVuZApyZXNjdWUgPT4gZQogIHB1dHMgIiN7dGFnfSBFbmNyeXB0aW9uIGJhY2tmaWxsIHNraXBwZWQgKCN7ZS5jbGFzc306ICN7ZS5tZXNzYWdlfSkuIFN1cmUgc3RhcnRzIGFueXdheS4iCmVuZAoKYmVnaW4KICBlbWFpbCA9IEVOVlsiQURNSU5fRU1BSUwiXS50b19zLnN0cmlwLmRvd25jYXNlCiAgcGFzc3dvcmQgPSBFTlZbIkFETUlOX1BBU1NXT1JEIl0udG9fcwoKICBpZiBVc2VyLmV4aXN0cz8KICAgIHB1dHMgIiN7dGFnfSBTdXJlIGFscmVhZHkgaGFzIHVzZXJzOyBBRE1JTl9FTUFJTCBhbmQgQURNSU5fUEFTU1dPUkQgYXJlIG5vdCB1c2VkIGFnYWluLiBDaGFuZ2UgeW91ciBwYXNzd29yZCBpbiBTdXJlJ3Mgc2V0dGluZ3MuIgogIGVsc2lmIGVtYWlsLmVtcHR5PyB8fCBwYXNzd29yZC5lbXB0eT8KICAgIHB1dHMgIiN7dGFnfSBObyBhZG1pbiBjcmVhdGVkOiBBRE1JTl9FTUFJTCBvciBBRE1JTl9QQVNTV09SRCBpcyBlbXB0eS4gU2V0IGJvdGggb24gdGhlIFN1cmUgc2VydmljZSAoVmFyaWFibGVzIHRhYik7IGl0IHJlZGVwbG95cyBhbmQgY3JlYXRlcyB0aGUgYWRtaW4uIgogIGVsc2UKICAgIGNyZWF0ZWQgPSBmYWxzZQogICAgQWN0aXZlUmVjb3JkOjpCYXNlLnRyYW5zYWN0aW9uIGRvCiAgICAgIFVzZXIubG9ja19maXJzdF91c2VyX3JvbGUhCiAgICAgIHJhaXNlIEFjdGl2ZVJlY29yZDo6Um9sbGJhY2sgaWYgVXNlci5leGlzdHM/CgogICAgICB1c2VyID0gVXNlci5uZXcoZW1haWw6IGVtYWlsLCBwYXNzd29yZDogcGFzc3dvcmQsIHBhc3N3b3JkX2NvbmZpcm1hdGlvbjogcGFzc3dvcmQsCiAgICAgICAgICAgICAgICAgICAgICBmYW1pbHk6IEZhbWlseS5uZXcsIHJvbGU6IFVzZXIucm9sZV9mb3JfbmV3X2ZhbWlseV9jcmVhdG9yKQogICAgICBpZiB1c2VyLnNhdmUKICAgICAgICBjcmVhdGVkID0gdHJ1ZQogICAgICBlbHNlCiAgICAgICAgcHV0cyAiI3t0YWd9IE5vIGFkbWluIGNyZWF0ZWQ6ICN7dXNlci5lcnJvcnMuZnVsbF9tZXNzYWdlcy5qb2luKCc7ICcpfS4gRml4IEFETUlOX0VNQUlMIG9yIEFETUlOX1BBU1NXT1JEIG9uIHRoZSBTdXJlIHNlcnZpY2UgKFZhcmlhYmxlcyB0YWIpOyBpdCByZWRlcGxveXMgYW5kIHRyaWVzIGFnYWluLiIKICAgICAgICByYWlzZSBBY3RpdmVSZWNvcmQ6OlJvbGxiYWNrCiAgICAgIGVuZAogICAgZW5kCgogICAgaWYgY3JlYXRlZAogICAgICBwdXRzICIje3RhZ30gQWRtaW4gY3JlYXRlZDogc2lnbiBpbiBhcyAje2VtYWlsfSB3aXRoIHRoZSBwYXNzd29yZCBmcm9tIHRoZSBkZXBsb3kgZm9ybS4gU2lnbi11cCBpcyBpbnZpdGUtb25seSAoT05CT0FSRElOR19TVEFURT1pbnZpdGVfb25seSk6IGFkZCB5b3VyIGhvdXNlaG9sZCBmcm9tIFNldHRpbmdzLiIKICAgICAgd2VhayA9IFtdCiAgICAgIHdlYWsgPDwgInVwcGVyIGFuZCBsb3dlciBjYXNlIGxldHRlcnMiIHVubGVzcyBwYXNzd29yZC5tYXRjaD8oL1tBLVpdLykgJiYgcGFzc3dvcmQubWF0Y2g/KC9bYS16XS8pCiAgICAgIHdlYWsgPDwgImEgbnVtYmVyIiB1bmxlc3MgcGFzc3dvcmQubWF0Y2g/KC9cZC8pCiAgICAgIHdlYWsgPDwgImEgc3ltYm9sIiB1bmxlc3MgcGFzc3dvcmQubWF0Y2g/KC9bIUAjJCVeJiooKSwuPyI6e318PD5dLykKICAgICAgcHV0cyAiI3t0YWd9IE5vdGU6IHRoZSBwYXNzd29yZCBsYWNrcyAje3dlYWsuam9pbignLCAnKX0sIHdoaWNoIFN1cmUncyBvd24gc2lnbi11cCBhc2tzIGZvci4gQ29uc2lkZXIgYSBzdHJvbmdlciBvbmUgaW4gU3VyZSdzIHNldHRpbmdzLiIgaWYgd2Vhay5hbnk/CiAgICBlbmQKICBlbmQKcmVzY3VlID0+IGUKICBwdXRzICIje3RhZ30gQWRtaW4gc2V0dXAgZmFpbGVkICgje2UuY2xhc3N9OiAje2UubWVzc2FnZX0pLiBTdXJlIHN0YXJ0cyBhbnl3YXk7IHJlZGVwbG95IHRoZSBTdXJlIHNlcnZpY2UgdG8gdHJ5IGFnYWluLiIKZW5kCg== | base64 -d > /tmp/railway-admin.rb; ./bin/rails runner /tmp/railway-admin.rb; exec /rails/bin/docker-entrypoint bin/rails server"`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/sure-w-admin-login)
