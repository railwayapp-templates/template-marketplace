# Deploy Flagsmith | (Just Updated) Feature Flag Server, LaunchDarkly Alternative, Admin And SDK Keys Ready on Railway

Flagsmith feature flags and remote config API, admin and SDK keys set

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flagsmith-or-just-updated-feature-flag-s)

## About

**Built for an LLM agent to deploy and use.** There is no setup wizard and nothing to fill in: the admin login, an admin API token, an environment key for client SDKs and a server key for server SDKs are generated at deploy time and are valid from the first boot. Signup and the first-visitor admin claim are closed. The contract below lists every URL, variable name and the one script that proves it works.

Flagsmith is an open-source feature flag and remote config service: gradual rollouts, segments, A/B tests, kill switches and per-environment values, with SDKs for most languages. This template runs Flagsmith (API and admin dashboard) together with a PostgreSQL database.

This template runs two services. `flagsmith` is the official **Flagsmith 2.288.2** image (`flagsmith/flagsmith`, pinned by digest), serving the dashboard and the API from one container. It is stateless: flags, projects, users and keys all live in PostgreSQL. `postgres` is the official **postgres:17-alpine** image with a volume at `/var/lib/postgresql`, reachable only on the private network. The `flagsmith` start command waits for the database, runs migrations, then creates or re-applies the admin user, an organisation named Default, a project named Default and an environment named Production with the keys taken from the service variables, and starts the server. The same values apply after every redeploy. Allow about two minutes for the first deploy to turn healthy.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `flagsmith` service, used as `FLAGSMITH_URL`. It serves the dashboard at `/`, the admin API under `/api/v1` and the SDK API under `/api/v1/flags`.
- Private URL: `http://flagsmith.railway.internal:8080`
- Credentials: dashboard login with the email in `FLAGSMITH_ADMIN_EMAIL` and the password in `FLAGSMITH_ADMIN_PASSWORD`; `FLAGSMITH_ADMIN_API_TOKEN` (full admin API access), `FLAGSMITH_ENVIRONMENT_KEY` (client-side SDKs, environment Production) and `FLAGSMITH_SERVER_KEY` (server-side SDKs, same environment).
- Auth: admin API, send `Authorization: Token` followed by the admin token. SDK API, send the header `X-Environment-Key` with the environment key or the server key.
- Health: `GET /health` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| flagsmith | `flagsmith/flagsmith:2.288.2@sha256:803ea1a3ba79806dd9a35043a4e5bb53f8fdddd7776ba3bdaa9a118cc8a3589b` | Web service |
| postgres | `postgres:17-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DJANGO_SECRET_KEY` | flagsmith | (secret) |
| `FLAGSMITH_ADMIN_PASSWORD` | flagsmith | (secret) |
| `FLAGSMITH_ADMIN_API_TOKEN` | flagsmith | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBib290IGZvciBGbGFnc21pdGggKEFQSSArIGFkbWluIGRhc2hib2FyZCBpbiBvbmUgY29udGFpbmVyKS4KIwojIFRoZSBzdG9jayBpbWFnZSByZWFkcyBpdHMgc2V0dGluZ3MgZnJvbSB0aGUgZW52aXJvbm1lbnQsIGJ1dCBhIHRlbXBsYXRlIGNhbm5vdCBjYXJyeQojIGxpdGVyYWxzICh0ZW1wbGF0ZUdlbmVyYXRlIGRyb3BzIHRoZW0pLCBzbyB0aGV5IGFyZSBleHBvcnRlZCBoZXJlLiBJdCBhbHNvIGhhcyBubyB3YXkKIyB0byBzZXQgYW4gYWRtaW4gcGFzc3dvcmQgZnJvbSB0aGUgZW52aXJvbm1lbnQ6IHRoZSBmaXJzdCB2aXNpdG9yIHRvIHRoZSBpbml0IFVSTCB3b3VsZAojIGNsYWltIHRoZSBhZG1pbiBhY2NvdW50LiBUaGlzIHNjcmlwdCBtaWdyYXRlcywgdGhlbiBjcmVhdGVzIHRoZSBhZG1pbiwgYW4gb3JnYW5pc2F0aW9uLAojIGEgcHJvamVjdCwgYSBmaXhlZCBlbnZpcm9ubWVudCBrZXkgYW5kIGZpeGVkIEFQSSB0b2tlbnMgZnJvbSBnZW5lcmF0ZWQgdmFyaWFibGVzCiMgKGlkZW1wb3RlbnQpLCBhbmQgc3dpdGNoZXMgdGhlIGluaXQgVVJMIGFuZCBvcGVuIHJlZ2lzdHJhdGlvbiBvZmYuCnNldCAtZXUKCmV4cG9ydCBQT1JUPSIke1BPUlQ6LTgwODB9IgpleHBvcnQgR1VOSUNPUk5fQ01EX0FSR1M9Ii0tYmluZCBbOjpdOiRQT1JUIgpleHBvcnQgREpBTkdPX0FMTE9XRURfSE9TVFM9IioiCmV4cG9ydCBESkFOR09fQ1NSRl9UUlVTVEVEX09SSUdJTlM9Imh0dHBzOi8vJHtSQUlMV0FZX1BVQkxJQ19ET01BSU46LWxvY2FsaG9zdH0iCmV4cG9ydCBVU0VfWF9GT1JXQVJERURfSE9TVD10cnVlCmV4cG9ydCBBTExPV19BRE1JTl9JTklUSUFUSU9OX1ZJQV9VUkw9RmFsc2UKZXhwb3J0IEFMTE9XX1JFR0lTVFJBVElPTl9XSVRIT1VUX0lOVklURT1GYWxzZQpleHBvcnQgR1VOSUNPUk5fV09SS0VSUz0iJHtHVU5JQ09STl9XT1JLRVJTOi0yfSIKCmVjaG8gIltyYWlsd2F5XSBmbGFnc21pdGggdWlkPSQoaWQgLXUpIHBvcnQ9JFBPUlQgYWRtaW49JEZMQUdTTUlUSF9BRE1JTl9FTUFJTCIKCmZsYWdzbWl0aCB3YWl0Zm9yZGIKZmxhZ3NtaXRoIG1pZ3JhdGUKCmNhdCA+IC90bXAvYm9vdHN0cmFwLnB5IDw8J0VPUFknCmltcG9ydCBvcwoKZnJvbSBkamFuZ28uY29udHJpYi5hdXRoIGltcG9ydCBnZXRfdXNlcl9tb2RlbApmcm9tIHJlc3RfZnJhbWV3b3JrLmF1dGh0b2tlbi5tb2RlbHMgaW1wb3J0IFRva2VuCgpmcm9tIGVudmlyb25tZW50cy5tb2RlbHMgaW1wb3J0IEVudmlyb25tZW50LCBFbnZpcm9ubWVudEFQSUtleQpmcm9tIG9yZ2FuaXNhdGlvbnMubW9kZWxzIGltcG9ydCBPcmdhbmlzYXRpb24sIE9yZ2FuaXNhdGlvblJvbGUsIFVzZXJPcmdhbmlzYXRpb24KZnJvbSBwcm9qZWN0cy5tb2RlbHMgaW1wb3J0IFByb2plY3QKClVzZXIgPSBnZXRfdXNlcl9tb2RlbCgpCmVtYWlsID0gb3MuZW52aXJvblsiRkxBR1NNSVRIX0FETUlOX0VNQUlMIl0uc3RyaXAoKS5sb3dlcigpCnBhc3N3b3JkID0gb3MuZW52aXJvblsiRkxBR1NNSVRIX0FETUlOX1BBU1NXT1JEIl0KCnVzZXIgPSBVc2VyLm9iamVjdHMuZmlsdGVyKGVtYWlsX19pZXhhY3Q9ZW1haWwpLmZpcnN0KCkKaWYgdXNlciBpcyBOb25lOgogICAgdXNlciA9IFVzZXIub2JqZWN0cy5jcmVhdGVfc3VwZXJ1c2VyKAogICAgICAgIGVtYWlsPWVtYWlsLAogICAgICAgIHBhc3N3b3JkPXBhc3N3b3JkLAogICAgICAgIGZpcnN0X25hbWU9IkFkbWluIiwKICAgICAgICBsYXN0X25hbWU9IkZsYWdzbWl0aCIsCiAgICAgICAgc2lnbl91cF90eXBlPSJOT19JTlZJVEUiLAogICAgICAgIGlzX2FjdGl2ZT1UcnVlLAogICAgKQogICAgcHJpbnQoIltyYWlsd2F5XSBjcmVhdGVkIGFkbWluIiwgZW1haWwpCmVsc2U6CiAgICB1c2VyLnNldF9wYXNzd29yZChwYXNzd29yZCkKICAgIHVzZXIuaXNfYWN0aXZlID0gVHJ1ZQogICAgdXNlci5zYXZlKCkKICAgIHByaW50KCJbcmFpbHdheV0gYWRtaW4iLCBlbWFpbCwgInBhc3N3b3JkIHJlLWFwcGxpZWQiKQoKb3JnID0gT3JnYW5pc2F0aW9uLm9iamVjdHMuZmlsdGVyKG5hbWU9IkRlZmF1bHQiKS5maXJzdCgpIG9yIE9yZ2FuaXNhdGlvbi5vYmplY3RzLmNyZWF0ZShuYW1lPSJEZWZhdWx0IikKaWYgbm90IFVzZXJPcmdhbmlzYXRpb24ub2JqZWN0cy5maWx0ZXIodXNlcj11c2VyLCBvcmdhbmlzYXRpb249b3JnKS5leGlzdHMoKToKICAgIHVzZXIuYWRkX29yZ2FuaXNhdGlvbihvcmcsIE9yZ2FuaXNhdGlvblJvbGUuQURNSU4pCgpwcm9qZWN0ID0gUHJvamVjdC5vYmplY3RzLmZpbHRlcihvcmdhbmlzYXRpb249b3JnLCBuYW1lPSJEZWZhdWx0IikuZmlyc3QoKQppZiBwcm9qZWN0IGlzIE5vbmU6CiAgICBwcm9qZWN0ID0gUHJvamVjdC5vYmplY3RzLmNyZWF0ZShuYW1lPSJEZWZhdWx0Iiwgb3JnYW5pc2F0aW9uPW9yZykKCmVudiA9IEVudmlyb25tZW50Lm9iamVjdHMuZmlsdGVyKHByb2plY3Q9cHJvamVjdCwgbmFtZT0iUHJvZHVjdGlvbiIpLmZpcnN0KCkKaWYgZW52IGlzIE5vbmU6CiAgICBlbnYgPSBFbnZpcm9ubWVudC5vYmplY3RzLmNyZWF0ZShuYW1lPSJQcm9kdWN0aW9uIiwgcHJvamVjdD1wcm9qZWN0KQpjbGllbnRfa2V5ID0gb3MuZW52aXJvblsiRkxBR1NNSVRIX0VOVklST05NRU5UX0tFWSJdCmlmIGVudi5hcGlfa2V5ICE9IGNsaWVudF9rZXk6CiAgICBlbnYuYXBpX2tleSA9IGNsaWVudF9rZXkKICAgIGVudi5zYXZlKCkKCnNlcnZlcl9rZXkgPSBvcy5lbnZpcm9uWyJGTEFHU01JVEhfU0VSVkVSX0tFWSJdCkVudmlyb25tZW50QVBJS2V5Lm9iamVjdHMuZmlsdGVyKGVudmlyb25tZW50PWVudikuZXhjbHVkZShrZXk9c2VydmVyX2tleSkuZGVsZXRlKCkKaWYgbm90IEVudmlyb25tZW50QVBJS2V5Lm9iamVjdHMuZmlsdGVyKGtleT1zZXJ2ZXJfa2V5KS5leGlzdHMoKToKICAgIEVudmlyb25tZW50QVBJS2V5Lm9iamVjdHMuY3JlYXRlKGVudmlyb25tZW50PWVudiwgbmFtZT0icmFpbHdheS1zZXJ2ZXIta2V5Iiwga2V5PXNlcnZlcl9rZXkpCgp0b2tlbiA9IG9zLmVudmlyb25bIkZMQUdTTUlUSF9BRE1JTl9BUElfVE9LRU4iXQpUb2tlbi5vYmplY3RzLmZpbHRlcih1c2VyPXVzZXIpLmV4Y2x1ZGUoa2V5PXRva2VuKS5kZWxldGUoKQppZiBub3QgVG9rZW4ub2JqZWN0cy5maWx0ZXIoa2V5PXRva2VuKS5leGlzdHMoKToKICAgIFRva2VuLm9iamVjdHMuY3JlYXRlKHVzZXI9dXNlciwga2V5PXRva2VuKQpwcmludCgiW3JhaWx3YXldIGJvb3RzdHJhcCBkb25lOiBvcmciLCBvcmcuaWQsICJwcm9qZWN0IiwgcHJvamVjdC5pZCwgImVudmlyb25tZW50IiwgZW52LmlkKQpFT1BZCgpmbGFnc21pdGggc2hlbGwgPCAvdG1wL2Jvb3RzdHJhcC5weQoKZXhlYyBmbGFnc21pdGggc2VydmUK | base64 -d > /tmp/boot.sh; exec /bin/sh /tmp/boot.sh'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/flagsmith-or-just-updated-feature-flag-s)
