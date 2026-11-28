# Deploy New API LLM Gateway on Railway

Self-hosted LLM gateway with a preset root login, Postgres and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/new-api-llm-gateway)

## About

New API is an open source, self-hosted LLM gateway. It puts OpenAI, Claude and Gemini compatible APIs in front of upstream providers such as OpenAI, Anthropic and Google, with model routing, API tokens, per user quotas, usage logs and cost accounting, all managed from a web console.

Hosting New API means running the Go gateway next to PostgreSQL for durable data and Redis for caching and rate limits, the same three services as the official Docker Compose file. This template pins the official `calciumion/new-api:v1.0.0-rc.49` image, sets `PORT=3000` so the Railway healthcheck hits `/api/status`, and generates `SESSION_SECRET` and `CRYPTO_SECRET` so logins survive redeploys.

New API ships without a default account: until setup is finished, anyone who opens the URL can make themselves the root user, and self registration is open by default. This template closes both gaps. Before the public port opens, the start command creates the root account from a password generated for your deploy and turns self registration off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| New API | `calciumion/new-api:v1.0.0-rc.49` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Redis | `redis:8.2.10` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | New API | UTC | Time zone for logs and daily statistics, for example Asia/Shanghai. |
| `PORT` | New API | 3000 | New API listen port. Railway's healthcheck and edge proxy probe $PORT, and new-api binds :$PORT (dual stack), so keep it at 3000 to match the public domain. |
| `SQL_DSN` | New API | - | PostgreSQL connection string over the private network. Without it New API falls back to SQLite in the container filesystem and loses data on redeploy. |
| `CRYPTO_SECRET` | New API | (secret) | Keys the HMAC for the Redis auth cache and artifact links. Set once and keep it stable. |
| `SESSION_SECRET` | New API | (secret) | Signs dashboard access tokens and refresh tokens. Without it a random value is used per boot and every redeploy logs everyone out. |
| `TRUSTED_PROXIES` | New API | 100.64.0.0/10 | Railway's edge reaches the container from 100.64.0.0/10. Trusting it lets New API read the real client IP for rate limits and token IP allow lists instead of treating every visitor as one address. |
| `ERROR_LOG_ENABLED` | New API | true | Record upstream errors in the usage log (upstream compose default). |
| `REDIS_CONN_STRING` | New API | - | Redis connection string over the private network (cache and rate limits). |
| `BATCH_UPDATE_ENABLED` | New API | true | Batch quota and usage writes to Postgres (upstream compose default). |
| `SESSION_COOKIE_SECURE` | New API | true | Secure refresh cookie plus strict Origin checks on refresh and logout. Requires SESSION_COOKIE_TRUSTED_URL. |
| `NEW_API_ADMIN_PASSWORD` | New API | (secret) | Password of the root account, generated per deploy. Log in at the public URL with NEW_API_ADMIN_USERNAME and this value. Only applied on first boot (8+ characters, no double quote or backslash); change it later in the console. |
| `NEW_API_ADMIN_USERNAME` | New API | (secret) | Username of the root (super admin) account that the start command creates on first boot. 12 characters or fewer. Only read while the database is still empty. |
| `NEW_API_REGISTER_ENABLED` | New API | false | false keeps self registration closed (upstream default is open and has no env switch, so the start command turns it off through the admin API). Set true if you want public signups. |
| `SESSION_COOKIE_TRUSTED_URL` | New API | - | Exact HTTPS origin of the console. If you add a custom domain, append it here (comma separated, no path) or logins stop refreshing. |
| `POSTGRES_DB` | Postgres | newapi | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private-network connection string referenced by New API as SQL_DSN. |
| `REDIS_URL` | Redis | - | Private-network connection string (includes port). Referenced by New API as REDIS_CONN_STRING. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password (passed to redis-server --requirepass by the start command). |

## Configuration

- **Start command:** `sh -c 'echo QlA9IiR7TkVXX0FQSV9CT09UU1RSQVBfUE9SVDotMzk5OX0iClU9IiR7TkVXX0FQSV9BRE1JTl9VU0VSTkFNRTotcm9vdH0iClA9IiR7TkVXX0FQSV9BRE1JTl9QQVNTV09SRDotfSIKQj0iaHR0cDovLzEyNy4wLjAuMTokQlAiCnBpZD0iIgpsb2coKSB7IGVjaG8gIltyYWlsd2F5LWJvb3RzdHJhcF0gJCoiOyB9CnN0b3AoKSB7CiAgWyAtbiAiJHBpZCIgXSB8fCByZXR1cm4gMAogIGtpbGwgLVRFUk0gIiRwaWQiIDI+L2Rldi9udWxsCiAgaT0wCiAgd2hpbGUga2lsbCAtMCAiJHBpZCIgMj4vZGV2L251bGwgJiYgWyAiJGkiIC1sdCAzMCBdOyBkbyBzbGVlcCAxOyBpPSQoKGkgKyAxKSk7IGRvbmUKICBraWxsIC1LSUxMICIkcGlkIiAyPi9kZXYvbnVsbAogIHdhaXQgIiRwaWQiIDI+L2Rldi9udWxsCiAgcGlkPSIiCn0KZmFpbCgpIHsgbG9nICJGQVRBTDogJCoiOyBzdG9wOyBleGl0IDE7IH0KcG9zdCgpIHsgd2dldCAtcSAtTyAtIC0tY29udGVudC1vbi1lcnJvciAtLWhlYWRlciAnQ29udGVudC1UeXBlOiBhcHBsaWNhdGlvbi9qc29uJyAiJEAiIDI+L2Rldi9udWxsOyB9CnRyYXAgJ3N0b3A7IGV4aXQgMTQzJyBURVJNIElOVAphdHRlbXB0PTAKd2hpbGUgOjsgZG8KICBhdHRlbXB0PSQoKGF0dGVtcHQgKyAxKSkKICBQT1JUPSIkQlAiIC9uZXctYXBpICIkQCIgJgogIHBpZD0kIQogIG49MAogIHVwPTAKICB3aGlsZSBraWxsIC0wICIkcGlkIiAyPi9kZXYvbnVsbDsgZG8KICAgIGlmIHdnZXQgLXEgLU8gL2Rldi9udWxsICIkQi9hcGkvc3RhdHVzIiAyPi9kZXYvbnVsbDsgdGhlbiB1cD0xOyBicmVhazsgZmkKICAgIG49JCgobiArIDEpKQogICAgWyAiJG4iIC1ndCAyNDAgXSAmJiBmYWlsICJuZXctYXBpIGRpZCBub3QgYW5zd2VyIG9uIHRoZSBib290c3RyYXAgcG9ydCB3aXRoaW4gMjQwIHMiCiAgICBzbGVlcCAxCiAgZG9uZQogIFsgIiR1cCIgPSAxIF0gJiYgYnJlYWsKICB3YWl0ICIkcGlkIiAyPi9kZXYvbnVsbAogIHBpZD0iIgogIFsgIiRhdHRlbXB0IiAtZ2UgNDAgXSAmJiB7IGxvZyAiRkFUQUw6IG5ldy1hcGkgZXhpdGVkIGR1cmluZyBib290c3RyYXAgNDAgdGltZXMgKGRhdGFiYXNlIG9yIFJlZGlzIHVucmVhY2hhYmxlPykiOyBleGl0IDE7IH0KICBsb2cgIm5ldy1hcGkgZXhpdGVkIGJlZm9yZSBpdCB3YXMgcmVhZHkgKGF0dGVtcHQgJGF0dGVtcHQpLCByZXRyeWluZyBpbiAzIHMiCiAgc2xlZXAgMwpkb25lCmNhc2UgIiQod2dldCAtcSAtTyAtICIkQi9hcGkvc2V0dXAiIDI+L2Rldi9udWxsKSIgaW4KICAqJyJzdGF0dXMiOnRydWUnKikgbG9nICJpbnN0YW5jZSBhbHJlYWR5IGluaXRpYWxpemVkIiA7OwogIConInN0YXR1cyI6ZmFsc2UnKikKICAgIFsgIiR7I1B9IiAtZ2UgOCBdIHx8IGZhaWwgIk5FV19BUElfQURNSU5fUEFTU1dPUkQgbXVzdCBiZSBhdCBsZWFzdCA4IGNoYXJhY3RlcnMiCiAgICBbICIkeyNVfSIgLWxlIDEyIF0gfHwgZmFpbCAiTkVXX0FQSV9BRE1JTl9VU0VSTkFNRSBtdXN0IGJlIDEyIGNoYXJhY3RlcnMgb3IgZmV3ZXIiCiAgICBjYXNlICIkVSRQIiBpbiAqJyInKiB8IConXCcqKSBmYWlsICJORVdfQVBJX0FETUlOX1VTRVJOQU1FIC8gTkVXX0FQSV9BRE1JTl9QQVNTV09SRCBtdXN0IG5vdCBjb250YWluIGEgZG91YmxlIHF1b3RlIG9yIGJhY2tzbGFzaCIgOzsgZXNhYwogICAgcj0iJChwb3N0IC0tcG9zdC1kYXRhICJ7XCJ1c2VybmFtZVwiOlwiJFVcIixcInBhc3N3b3JkXCI6XCIkUFwiLFwiY29uZmlybVBhc3N3b3JkXCI6XCIkUFwiLFwiU2VsZlVzZU1vZGVFbmFibGVkXCI6ZmFsc2UsXCJEZW1vU2l0ZUVuYWJsZWRcIjpmYWxzZX0iICIkQi9hcGkvc2V0dXAiKSIKICAgIGNhc2UgIiRyIiBpbgogICAgICAqJyJzdWNjZXNzIjp0cnVlJyopIGxvZyAicm9vdCBhY2NvdW50IGNyZWF0ZWQgZnJvbSBORVdfQVBJX0FETUlOX1VTRVJOQU1FIC8gTkVXX0FQSV9BRE1JTl9QQVNTV09SRCIgOzsKICAgICAgKikgZmFpbCAiUE9TVCAvYXBpL3NldHVwIHdhcyByZWplY3RlZDogJHIiIDs7CiAgICBlc2FjCiAgICA7OwogICopIGZhaWwgInVuZXhwZWN0ZWQgYW5zd2VyIGZyb20gR0VUIC9hcGkvc2V0dXAiIDs7CmVzYWMKaWYgWyAiJHtORVdfQVBJX1JFR0lTVEVSX0VOQUJMRUQ6LWZhbHNlfSIgIT0gInRydWUiIF07IHRoZW4KICBjYXNlICIkKHdnZXQgLXEgLU8gLSAiJEIvYXBpL3N0YXR1cyIgMj4vZGV2L251bGwpIiBpbgogICAgKicicmVnaXN0ZXJfZW5hYmxlZCI6dHJ1ZScqKQogICAgICB0PSIkKHBvc3QgLS1wb3N0LWRhdGEgIntcInVzZXJuYW1lXCI6XCIkVVwiLFwicGFzc3dvcmRcIjpcIiRQXCJ9IiAiJEIvYXBpL3VzZXIvbG9naW4iIHwgc2VkIC1uICdzLy4qImFjY2Vzc190b2tlbiI6IlwoW14iXSpcKSIuKi9cMS9wJykiCiAgICAgIGlmIFsgLW4gIiR0IiBdOyB0aGVuCiAgICAgICAgcj0iJChwb3N0IC0taGVhZGVyICJBdXRob3JpemF0aW9uOiBCZWFyZXIgJHQiIC0tbWV0aG9kPVBVVCAtLWJvZHktZGF0YSAneyJrZXkiOiJSZWdpc3RlckVuYWJsZWQiLCJ2YWx1ZSI6ImZhbHNlIn0nICIkQi9hcGkvb3B0aW9uLyIpIgogICAgICAgIGNhc2UgIiRyIiBpbgogICAgICAgICAgKicic3VjY2VzcyI6dHJ1ZScqKSBsb2cgInNlbGYgcmVnaXN0cmF0aW9uIGRpc2FibGVkIChzZXQgTkVXX0FQSV9SRUdJU1RFUl9FTkFCTEVEPXRydWUgdG8gYWxsb3cgc2lnbnVwcykiIDs7CiAgICAgICAgICAqKSBmYWlsICJjb3VsZCBub3QgZGlzYWJsZSBzZWxmIHJlZ2lzdHJhdGlvbjogJHIiIDs7CiAgICAgICAgZXNhYwogICAgICBlbHNlCiAgICAgICAgbG9nICJXQVJOSU5HOiBzZWxmIHJlZ2lzdHJhdGlvbiBpcyBPTiBhbmQgbG9naW4gd2l0aCBORVdfQVBJX0FETUlOX1BBU1NXT1JEIGZhaWxlZCAocGFzc3dvcmQgY2hhbmdlZCBpbiB0aGUgVUk/KS4gVHVybiBpdCBvZmYgaW4gU2V0dGluZ3Mgb3Igc2V0IE5FV19BUElfUkVHSVNURVJfRU5BQkxFRD10cnVlIHRvIHNpbGVuY2UgdGhpcy4iCiAgICAgIGZpCiAgICAgIDs7CiAgZXNhYwpmaQpzdG9wCnRyYXAgLSBURVJNIElOVApsb2cgImJvb3RzdHJhcCBkb25lLCBzdGFydGluZyBOZXcgQVBJIG9uIHBvcnQgJHtQT1JUOi0zMDAwfSIKZXhlYyAvbmV3LWFwaSAiJEAiCg== | base64 -d > /tmp/railway-start.sh && exec sh /tmp/railway-start.sh'`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no --bind :: 0.0.0.0'`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/new-api-llm-gateway)
