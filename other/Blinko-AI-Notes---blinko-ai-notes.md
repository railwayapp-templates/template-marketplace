# Deploy Blinko AI Notes on Railway

AI note taking with Postgres, admin seeded so the instance is not claimable

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/blinko-ai-notes)

## About

Blinko is an open source, self hosted note taking app for capturing quick ideas and longer notes, with tags, daily review, sharing, RSS feeds, file attachments and optional AI chat over your notes using the model provider you choose.

This template runs Blinko 1.8.9 (pinned, includes the 2026 security fixes) on port 1111 with a public domain, backed by Postgres 16 with its own volume. A second volume at `/app/.blinko` keeps uploaded files, backups and plugins across redeploys. An admin account is created from variables before the app starts listening, so nobody else can claim your instance, and migrations wait for Postgres instead of booting half broken.

After deploy:

1. Open the Blinko domain.
2. Sign in with `BLINKO_ADMIN_USERNAME` and `BLINKO_ADMIN_PASSWORD` from the Blinko service Variables tab.
3. Change your password in Settings.
4. Optional: add an AI provider (OpenAI, Ollama, LiteLLM and others) in Settings > AI, or S3 storage in Settings.

Keep "Allow register" off and do not enable SSO providers unless you want other people to create accounts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Blinko | `blinkospace/blinko:1.8.9` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Blinko | - | Optional time zone for scheduled jobs and daily review, for example Europe/London. |
| `PORT` | Blinko | 1111 | Blinko listens on 1111 (hardcoded upstream). Railway's healthcheck probes $PORT, so keep this at 1111. |
| `JWT_SECRET` | Blinko | (secret) | Signs login and API tokens. Changing it signs everyone out and invalidates API tokens. |
| `DATABASE_URL` | Blinko | - | Postgres connection string over the private network. Prisma migrations run on every boot and are retried until Postgres is ready. |
| `NEXTAUTH_URL` | Blinko | - | Same public origin; upstream asks for it when SSO is configured. |
| `NEXT_PUBLIC_BASE_URL` | Blinko | - | Public origin of this service (used for RSS links). Update it if you add a custom domain. |
| `BLINKO_ADMIN_PASSWORD` | Blinko | (secret) | Password for BLINKO_ADMIN_USERNAME (read it from this Variables tab). Used only when no account exists yet; change it later in Settings. |
| `BLINKO_ADMIN_USERNAME` | Blinko | (secret) | Superadmin account created on first boot, before the app accepts traffic. Letters, digits and . _ @ - only. |
| `POSTGRES_DB` | Postgres | blinko | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |

## Configuration

- **Start command:** `/usr/local/bin/dumb-init -- sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCBzY3JpcHQgZm9yIEJsaW5rbyAxLjguOS4gUmVwbGFjZXMgdGhlIGltYWdlJ3Mgc3RhcnQuc2ggKHdoaWNoIGlzCiMgIm5weCBwcmlzbWEgbWlncmF0ZSBkZXBsb3k7IG5vZGUgc2VydmVyL3NlZWQuanM7IG5vZGUgc2VydmVyL2luZGV4LmpzIiB3aXRoIG5vIGVycm9yIGhhbmRsaW5nKS4KIyBTaGlwcGVkIGJhc2U2NCBlbmNvZGVkIGluIHRoZSBCbGlua28gc2VydmljZSBzdGFydENvbW1hbmQ6IHJ1biAuL21ha2Utc3RhcnQtY29tbWFuZC5zaCBhZnRlciBlZGl0aW5nLgojCiMgMS4gUmV0cmllcyAicHJpc21hIG1pZ3JhdGUgZGVwbG95IiB1bnRpbCBQb3N0Z3JlcyBhY2NlcHRzIGNvbm5lY3Rpb25zIChSYWlsd2F5IHN0YXJ0cyBib3RoIHNlcnZpY2VzCiMgICAgYXQgb25jZSkuIFVwc3RyZWFtIGlnbm9yZXMgYSBmYWlsZWQgbWlncmF0aW9uIGFuZCBib290cyBhIHNlcnZlciB3aXRoIG5vIHNjaGVtYTsgd2UgZXhpdCBpbnN0ZWFkCiMgICAgc28gUmFpbHdheSByZXN0YXJ0cyB0aGUgY29udGFpbmVyLgojIDIuIENsYWltcyB0aGUgaW5zdGFuY2UgYmVmb3JlIHRoZSBIVFRQIHNlcnZlciBldmVyIGxpc3RlbnM6IGlmIHRoZSBhY2NvdW50cyB0YWJsZSBpcyBlbXB0eSwgaW5zZXJ0CiMgICAgQkxJTktPX0FETUlOX1VTRVJOQU1FIGFzIHN1cGVyYWRtaW4gd2l0aCBCTElOS09fQURNSU5fUEFTU1dPUkQgaGFzaGVkIGV4YWN0bHkgbGlrZSB1cHN0cmVhbQojICAgIChwcmlzbWEvc2VlZC50cyBoYXNoUGFzc3dvcmQ6IHBia2RmMiBzaGE1MTIsIDEwMDAgcm91bmRzLCAicGJrZGYyOjxzYWx0Pjo8aGV4PiIpLiBVcHN0cmVhbSBtYWtlcwojICAgIHRoZSBGSVJTVCBwZXJzb24gdG8gc2lnbiB1cCB0aGUgc3VwZXJhZG1pbiBhbmQgaGFzIG5vIGVudiB0byBkaXNhYmxlIHRoYXQsIHNvIHdpdGhvdXQgdGhpcyBzdGVwIGEKIyAgICBmcmVzaCBwdWJsaWMgZGVwbG95IGNhbiBiZSBjbGFpbWVkIGJ5IGFueW9uZS4gV2l0aCBhbiBhY2NvdW50IHByZXNlbnQsIHVwc3RyZWFtIHNpZ251cCBpcyBjbG9zZWQKIyAgICB1bmxlc3MgYW4gYWRtaW4gdHVybnMgb24gIkFsbG93IHJlZ2lzdGVyIiBpbiBTZXR0aW5ncy4KIyAzLiBSdW5zIHRoZSB1cHN0cmVhbSBzZWVkIChmb2xkZXJzLCBmb250cywgbGVnYWN5IGZpeGVzKSwgdGhlbiBleGVjcyB0aGUgc2VydmVyIG9uIDAuMC4wLjA6MTExMS4Kc2V0IC1ldQpjZCAvYXBwCgo6ICIke0RBVEFCQVNFX1VSTDo/REFUQUJBU0VfVVJMIGlzIG5vdCBzZXR9IgpBRE1JTl9VU0VSPSIke0JMSU5LT19BRE1JTl9VU0VSTkFNRTotYWRtaW59IgpBRE1JTl9QQVNTPSIke0JMSU5LT19BRE1JTl9QQVNTV09SRDotfSIKY2FzZSAiJEFETUlOX1VTRVIiIGluCiAgIiJ8KlshQS1aYS16MC05Ll9ALV0qKSBlY2hvICJbcmFpbHdheS1zdGFydF0gQkxJTktPX0FETUlOX1VTRVJOQU1FIG11c3QgbWF0Y2ggW0EtWmEtejAtOS5fQC1dKyIgPiYyOyBleGl0IDEgOzsKZXNhYwppZiBbICIkeyNBRE1JTl9QQVNTfSIgLWx0IDggXTsgdGhlbgogIGVjaG8gIltyYWlsd2F5LXN0YXJ0XSBCTElOS09fQURNSU5fUEFTU1dPUkQgbXVzdCBiZSBhdCBsZWFzdCA4IGNoYXJhY3RlcnMiID4mMjsgZXhpdCAxCmZpCgpta2RpciAtcCAvYXBwLy5ibGlua28vZmlsZXMgL2FwcC8uYmxpbmtvL3ZlY3RvciAvYXBwLy5ibGlua28vcGdkdW1wIC9hcHAvLmJsaW5rby9wbHVnaW5zCgpkZWFkbGluZT0kKCggJChkYXRlICslcykgKyAyNDAgKSkKYXR0ZW1wdD0xCnVudGlsIG5weCBwcmlzbWEgbWlncmF0ZSBkZXBsb3k7IGRvCiAgaWYgWyAiJChkYXRlICslcykiIC1nZSAiJGRlYWRsaW5lIiBdOyB0aGVuCiAgICBlY2hvICJbcmFpbHdheS1zdGFydF0gcHJpc21hIG1pZ3JhdGUgZGVwbG95IGtlcHQgZmFpbGluZyBmb3IgMjQwcywgZXhpdGluZyBzbyBSYWlsd2F5IHJlc3RhcnRzIiA+JjIKICAgIGV4aXQgMQogIGZpCiAgZWNobyAiW3JhaWx3YXktc3RhcnRdIG1pZ3JhdGUgYXR0ZW1wdCAkYXR0ZW1wdCBmYWlsZWQgKFBvc3RncmVzIG5vdCByZWFkeSB5ZXQ/KSwgcmV0cnlpbmcgaW4gNXMiID4mMgogIGF0dGVtcHQ9JCgoYXR0ZW1wdCArIDEpKQogIHNsZWVwIDUKZG9uZQoKSEFTSD0iJChCTElOS09fQURNSU5fUEFTU1dPUkQ9IiRBRE1JTl9QQVNTIiBub2RlIC1lICdjb25zdCBjPXJlcXVpcmUoImNyeXB0byIpO2NvbnN0IHM9Yy5yYW5kb21CeXRlcygxNikudG9TdHJpbmcoImhleCIpO3Byb2Nlc3Muc3Rkb3V0LndyaXRlKCJwYmtkZjI6IitzKyI6IitjLnBia2RmMlN5bmMocHJvY2Vzcy5lbnYuQkxJTktPX0FETUlOX1BBU1NXT1JELHMsMTAwMCw2NCwic2hhNTEyIikudG9TdHJpbmcoImhleCIpKScpIgpjYXQgPiAvdG1wL3JhaWx3YXktY2xhaW0uc3FsIDw8U1FMCldJVEggYSBBUyAoCiAgSU5TRVJUIElOVE8gImFjY291bnRzIiAoIm5hbWUiLCAibmlja25hbWUiLCAicGFzc3dvcmQiLCAicm9sZSIsICJ1cGRhdGVkQXQiKQogIFNFTEVDVCAnJEFETUlOX1VTRVInLCAnJEFETUlOX1VTRVInLCAnJEhBU0gnLCAnc3VwZXJhZG1pbicsIE5PVygpCiAgV0hFUkUgTk9UIEVYSVNUUyAoU0VMRUNUIDEgRlJPTSAiYWNjb3VudHMiKQogIFJFVFVSTklORyAiaWQiCikKSU5TRVJUIElOVE8gImNvbmZpZyIgKCJrZXkiLCAiY29uZmlnIiwgInVzZXJJZCIpIFNFTEVDVCAndGhlbWUnLCAneyJ2YWx1ZSI6InN5c3RlbSJ9JywgImlkIiBGUk9NIGE7ClNRTApucHggcHJpc21hIGRiIGV4ZWN1dGUgLS1maWxlIC90bXAvcmFpbHdheS1jbGFpbS5zcWwgLS1zY2hlbWEgcHJpc21hL3NjaGVtYS5wcmlzbWEKcm0gLWYgL3RtcC9yYWlsd2F5LWNsYWltLnNxbAplY2hvICJbcmFpbHdheS1zdGFydF0gYWRtaW4gY2xhaW0gc3RlcCBkb25lIChpbnNlcnRlZCBvbmx5IGlmIG5vIGFjY291bnQgZXhpc3RlZCkiCgpub2RlIHNlcnZlci9zZWVkLmpzCmV4ZWMgbm9kZSBzZXJ2ZXIvaW5kZXguanMK | base64 -d > /tmp/railway-start.sh && exec sh /tmp/railway-start.sh'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.blinko`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/blinko-ai-notes)
