# Deploy Whatomate on Railway

WhatsApp Business inbox, chatbots, campaigns and templates on the Cloud API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/whatsapp-business)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/whatsapp-business?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=whatomate)

[Whatomate](https://github.com/shridarpatil/whatomate) is an open-source WhatsApp Business platform built on Meta's official WhatsApp Cloud API. It gives a team one shared inbox for every WhatsApp conversation, with real-time chat, agent teams and assignment, canned replies with `/shortcuts`, and contact tags. On top of that come Meta-approved message templates, bulk campaigns with retries, keyword auto-replies and branching chatbot flows, AI replies from OpenAI, Anthropic or Google, outbound webhooks, an API, analytics, and fine-grained roles across several organizations. This template runs Whatomate 0.1.1-beta-0.18 on Railway with Postgres, a persistent Redis queue, file storage on a volume, and the first admin account ready on boot.

Deploy, wait for the green check, and open the Railway domain. Sign in with `WHATOMATE_DEFAULT_ADMIN__EMAIL` (set it to your email before deploying) and the generated `WHATOMATE_DEFAULT_ADMIN__PASSWORD`, both on the Whatomate service's Variables tab. Change the password in your profile afterwards; the variable is only used to create the account on the first boot.

**Connecting WhatsApp:** you need a Meta developer app with the WhatsApp product, a WhatsApp Business account and a phone number. In Whatomate, open Settings > Accounts and add the phone number ID, business account ID and access token from Meta. Then in Meta's app dashboard, under WhatsApp > Configuration, set:

- **Callback URL:** `https://your-app.up.railway.app/api/webhook`
- **Verify token:** the value of `WHATOMATE_WHATSAPP__WEBHOOK_VERIFY_TOKEN` from the Variables tab

and subscribe to the `messages` field. Incoming messages then appear in the inbox live. Add the app secret to the account in Whatomate as well, so incoming webhooks are checked against Meta's signature.

**Your data:** conversations, contacts, templates and settings are in the Postgres service. Uploaded media and IVR audio are on the Whatomate volume at `/data`. The message and campaign queue is in Redis, which writes to its own volume, so queued jobs survive a restart. Redeploys and upgrades keep all of it. WhatsApp access tokens are encrypted in the database with `WHATOMATE_APP__ENCRYPTION_KEY`, so never change that variable once accounts are connected.

**Custom domain:** add it under the Whatomate service's Settings > Networking, set `WHATOMATE_SERVER__PUBLIC_URL=https://chat.example.com` (scheme and host only), redeploy, and update the callback URL in Meta. The Railway domain keeps working.

**More settings:** every option in [Whatomate's configuration](https://shridarpatil.github.io/whatomate/getting-started/configuration/) can be set as a variable: `WHATOMATE_`, then the section and the key joined by a double underscore. For example, `WHATOMATE_STORAGE__TYPE=s3` with `WHATOMATE_STORAGE__S3_BUCKET`, `WHATOMATE_STORAGE__S3_REGION`, `WHATOMATE_STORAGE__S3_KEY` and `WHATOMATE_STORAGE__S3_SECRET` moves media to S3. A full config file at `/data/config.toml` also works; variables still override it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.10.3-alpine` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Whatomate | [two-workspaces/whatomate](https://github.com/two-workspaces/whatomate) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password |
| `POSTGRES_DB` | Postgres | whatomate | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |
| `TZ` | Whatomate | UTC | Time zone for business hours in IVR and chatbot flows, for example Europe/London. |
| `PORT` | Whatomate | 8080 | Port Whatomate listens on; the Railway domain points here. Leave it at 8080. |
| `WHATOMATE_JWT__SECRET` | Whatomate | (secret) | Signs sign-in sessions. Generated; keep it secret. |
| `WHATOMATE_REDIS__HOST` | Whatomate | - | Redis over the private network, for the message queue and live updates; leave as is. |
| `WHATOMATE_DATABASE__HOST` | Whatomate | - | Postgres over the private network; leave as is. |
| `WHATOMATE_DATABASE__NAME` | Whatomate | - | Postgres database; leave as is. |
| `WHATOMATE_DATABASE__USER` | Whatomate | (secret) | Postgres user; leave as is. |
| `WHATOMATE_REDIS__PASSWORD` | Whatomate | (secret) | Redis password; leave as is. |
| `WHATOMATE_DATABASE__PASSWORD` | Whatomate | (secret) | Postgres password; leave as is. |
| `WHATOMATE_SERVER__PUBLIC_URL` | Whatomate | - | Address people open Whatomate at. Set it to your custom domain when you add one. |
| `WHATOMATE_APP__ENCRYPTION_KEY` | Whatomate | - | Encrypts WhatsApp access tokens in the database. Generated; never change it once accounts are connected. |
| `WHATOMATE_DEFAULT_ADMIN__EMAIL` | Whatomate | admin@example.com | Email of the first admin, created on the first boot. Change it to yours before deploying. |
| `WHATOMATE_DEFAULT_ADMIN__PASSWORD` | Whatomate | (secret) | Generated password for the first admin; copy it from here to sign in. |
| `WHATOMATE_WHATSAPP__WEBHOOK_VERIFY_TOKEN` | Whatomate | (secret) | Verify token you paste into Meta's webhook settings, next to the callback URL https://YOUR-DOMAIN/api/webhook. |

## Configuration

- **Start command:** `/bin/sh -c "chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/whatsapp-business)
