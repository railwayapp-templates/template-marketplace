# Deploy Discourse Community Forum on Railway

Discourse forum with Sidekiq jobs, PostgreSQL, Redis and a first admin

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/discourse-community-forum)

## About

[Discourse](https://www.discourse.org) is the open-source discussion platform behind thousands of community, support and product forums. It has threaded topics and categories, real-time notifications, chat, moderation and trust levels, full-text search, single sign-on, an API and a large set of bundled plugins.

The template runs Discourse 2026.11.0-latest.2 from upstream's official `discourse/discourse` image, unmodified and pinned by digest, with PostgreSQL 18 (with pgvector) and Redis 8 on Railway's private network. The Discourse service runs nginx and the app server plus one supervised Sidekiq process, as Discourse's standard install does. Sidekiq sends email, delivers notifications, processes posts and uploads and runs scheduled jobs. Uploads, backups and logs stay on a Railway volume. Set DISCOURSE_ADMIN_EMAIL before you deploy. The first administrator is created on the first boot with that email and a generated password, which you copy from the Discourse service's variables. No email is needed to sign in for the first time.

Discourse confirms new accounts by email, so public sign-ups need an SMTP provider. Railway allows outbound SMTP only on the Pro plan and above. Without it, an administrator can activate pending accounts by hand. Upstream still calls the standalone image experimental and supports only its own Docker host install.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Discourse Redis | `redis:8.10.3-alpine@sha256:7958cfbb9d152f87dadfbc89f1b0b15938f0b81ff8982feb327476f4911935c3` | Database |
| Discourse PostgreSQL | `pgvector/pgvector:0.8.7-pg18-trixie@sha256:ab49524d18df7200b74ac9a475e1db6297fc1eb57da4c214c63d10ecc4b754fa` | Database |
| Discourse | `discourse/discourse:2026.11.0-latest.2@sha256:4aa1fffdd9a7a5ebb3950af2d356122997b302b45862f56d6524895c8c84eb4e` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Discourse Redis | (secret) | Generated Redis password (letters and digits, at least 16). |
| `POSTGRES_DB` | Discourse PostgreSQL | discourse | Database created on the first boot. |
| `POSTGRES_USER` | Discourse PostgreSQL | (secret) | PostgreSQL user created on the first boot (a superuser, as Discourse enables extensions in its migrations). |
| `POSTGRES_PASSWORD` | Discourse PostgreSQL | (secret) | Generated password of the PostgreSQL user. |
| `PORT` | Discourse | 80 | The image's nginx listens on port 80. |
| `UNICORN_WORKERS` | Discourse | 2 | Web worker processes. Each uses about 250 MB; raise it for more traffic. |
| `UNICORN_SIDEKIQS` | Discourse | 1 | Sidekiq processes started inside the Discourse service. Keep at least 1: Sidekiq sends email, notifications and processes posts and uploads. |
| `DISCOURSE_DB_HOST` | Discourse | - | Private host name of the PostgreSQL service. |
| `DISCOURSE_DB_NAME` | Discourse | - | PostgreSQL database name. |
| `DISCOURSE_DB_PORT` | Discourse | 5432 | PostgreSQL port. |
| `DISCOURSE_HOSTNAME` | Discourse | - | Host name of the forum, used in every link and email. Defaults to the Railway domain; set it to your own domain after adding one. |
| `DISCOURSE_REDIS_HOST` | Discourse | - | Private host name of the Redis service. |
| `DISCOURSE_REDIS_PORT` | Discourse | 6379 | Redis port. |
| `DISCOURSE_ADMIN_EMAIL` | Discourse | - | Email address of the first administrator. The account is created on the first boot without sending email; sign in with this address and DISCOURSE_ADMIN_PASSWORD. |
| `DISCOURSE_DB_PASSWORD` | Discourse | (secret) | PostgreSQL password, referenced from the PostgreSQL service. |
| `DISCOURSE_DB_USERNAME` | Discourse | (secret) | PostgreSQL user. |
| `DISCOURSE_ADMIN_PASSWORD` | Discourse | (secret) | Generated password of the first administrator (at least 15 characters). Used only while no administrator exists; change it later in your Discourse preferences. |
| `DISCOURSE_ADMIN_USERNAME` | Discourse | (secret) | Username of the first administrator (3 to 20 letters, digits, '_', '.' or '-'). Discourse reserves names such as admin and moderator. |
| `DISCOURSE_REDIS_PASSWORD` | Discourse | (secret) | Redis password, referenced from the Redis service. |
| `DISCOURSE_SECRET_KEY_BASE` | Discourse | (secret) | Generated key that signs sessions and cookies (128 hex characters). Changing it signs everyone out. |

## Configuration

- **Start command:** `/bin/sh -ec "printf %s 'H4sIAAAAAAACA31UYW/bNhD9zl/xQmdp7Fm2ugwOajcFCrQF9qmDs6HDiqBgyJNFWCI1HmXHS/zfB0r24hTD/MGWybv33r270+Bsem/dlEsxwJKMZXBUIWIbVNNQmOBLsJEYsSQ0innrg4F10UOhCXajIkF7V9gVClsRrONIyogBfNElaV/XyhlU1tEYa6KmB0vwzmTeVTsYFRWsg4IubWWOqUtlq63aiQE2vmprGiMBxZIcQut6GFurFb1i+K0DuRh2jbcujrEtrS5hgk90vgsNqTwxQMuprt9KOkk4IPito8ClbVDYB/DaNgzVyzM2kI4+7BBLFVH6yiQw5XaxtG6F1tFDQzqSGYNbXUL1AivP8cfCt85ARSgUgbg8FPSKEbyPY3BS2IlrAjUqHAzv3XhmtpGpKiaCKSKjVohC2epyiEeQLj1kV2HWNXCO85HEu4ufFqAHGzH7eYG9EMcW3sjzx+XHD7/cfvv1/e3tl8/LD/NsL4VWTJDnj8ewvYR1ApASTxh9PXuf/amyv/Pszd1oiEQO+RIFdcsR94SKYqTAXceMXdnISK2WWCwEsdLia+IZnBBlK8LrGe7w9PQ/0KXaUDKyIsUxxetSBaUTlxQideqbseFmmp6mfcfrtbEBWZMIjwF7KWyBpOHSGmTtUOIGOe5wcdGfclQRmcYPv79MG0qc3fSjhLtFN4wC0GWanu503t+95CqsEG2teI38+lr0+9LplOeX9TpS3SAzmMa66TVnfcjkj+4zlIeU1LXn5H0fO0knqXUR7/6930u8ffvx8ydxb53BCNl8PhKNDxGzq+s3IhlyIlD0y9jt4o748LfgndOgDYUdkxacnL+a5Tle4yp95zlm3U+ei0B/tTaNLjNOxkckCf9pdG/dwbhs+b13J1XKBQorWpeG/ruJOPIIeiCNacthWnmtqu6VZrxeU8ied3zCJQ4bQmFDASduiX8AVjyDkQgFAAA=' | base64 -d | gunzip >/tmp/redis-start.sh; exec /bin/sh /tmp/redis-start.sh"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/bash -ec "printf %s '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' | base64 -d | gunzip >/tmp/discourse-start.sh; exec /bin/bash /tmp/discourse-start.sh"`
- **Healthcheck:** `/srv/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/shared`

**Category:** Other

[View on Railway →](https://railway.com/deploy/discourse-community-forum)
