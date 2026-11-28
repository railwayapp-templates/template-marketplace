# Deploy Typebot on Railway

Visual chatbot builder with sign-in that works before you add SMTP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/typebot-production)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/typebot-production?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=typebot-production)

[Typebot](https://typebot.io/) is an open-source chatbot builder. You drag text, image, video and input blocks onto a canvas, add conditions, variables, webhooks and AI blocks (OpenAI, Anthropic, Mistral and others), and publish the result as a full-page bot, a chat bubble or an inline widget on your site, or as a WhatsApp bot. Every conversation is saved, so you can see results and drop-off per block. This template runs Typebot 3.19.1 from the official images: the builder where you design bots, the viewer that serves them to visitors, and Postgres. You can sign in as soon as the deploy is green, before setting up an email provider.

The stack is three services: Typebot (the builder), Viewer and Postgres.

- **Upstream's images, pinned.** The builder and viewer run `baptistearno/typebot-builder` and `baptistearno/typebot-viewer` at a fixed release (3.19.1), not `latest`. The builder has a thin wrapper ([source](https://github.com/two-workspaces/typebot)) that adds one entrypoint script and a small mail catcher. Upgrading means bumping the tag.
- **Sign-in without SMTP.** Typebot has no passwords. You sign in with a 6-digit code it emails you, or with OAuth. Without a mail server a fresh install has no way in, and Railway only allows outbound SMTP on the Pro plan. So until you set `SMTP_HOST`, the builder sends its emails to a mail catcher on localhost, which prints each sign-in code (and a one-click sign-in link) to the Typebot service's deploy logs. As soon as you add SMTP, codes go out by email instead.
- **Sign-up closed.** `DISABLE_SIGNUP=true`: only `ADMIN_EMAIL` and people you invite to a workspace can create accounts, so nobody else can use your instance. `ADMIN_EMAIL` also gets the unlimited plan, with no limits on chats or seats.
- **Generated secrets.** The 32-character `ENCRYPTION_SECRET`, which encrypts credentials saved in blocks (API keys, OAuth tokens), and the database password are generated at deploy time. Both services share the key.
- **Migrations on every boot.** The builder applies the database migrations before it starts, and Railway's health check only switches traffic once they finish. The viewer starts after the builder.
- **IPv6-ready.** Both Next.js servers listen on `::`, so they work on Railway's private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Typebot | [two-workspaces/typebot](https://github.com/two-workspaces/typebot) | Web service |
| Postgres | `postgres:17.12-alpine` | Database |
| Viewer | `baptistearno/typebot-viewer:3.19.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Typebot | 3000 | Port the builder listens on - leave as is |
| `HOSTNAME` | Typebot | :: | Listen on IPv4 and IPv6 - leave as is |
| `SMTP_HOST` | Typebot | - | SMTP server for sign-in codes, invitations and Send email blocks (Railway allows outbound SMTP on Pro only). Empty = codes go to the deploy logs |
| `SMTP_PORT` | Typebot | 587 | SMTP port |
| `ADMIN_EMAIL` | Typebot | - | Your email - the account allowed to sign up, with the unlimited plan. Sign-in codes are printed to this service's deploy logs until you add SMTP |
| `SMTP_SECURE` | Typebot | false | true for implicit TLS (port 465), false for STARTTLS (587) |
| `DATABASE_URL` | Typebot | - | Postgres on the private network |
| `NEXTAUTH_URL` | Typebot | - | Public URL of the builder - set it to your custom domain after adding one |
| `SMTP_PASSWORD` | Typebot | (secret) | SMTP password |
| `SMTP_USERNAME` | Typebot | (secret) | SMTP username |
| `DISABLE_SIGNUP` | Typebot | true | Only ADMIN_EMAIL and people you invite can create accounts; set to false to open sign-up |
| `GITHUB_CLIENT_ID` | Typebot | - | GitHub OAuth app client ID, to add Sign in with GitHub |
| `ENCRYPTION_SECRET` | Typebot | (secret) | Encrypts stored credentials (API keys, OAuth tokens in blocks). Exactly 32 characters - BACK IT UP, changing it breaks saved credentials |
| `GITHUB_CLIENT_SECRET` | Typebot | (secret) | GitHub OAuth app client secret |
| `NEXT_PUBLIC_SMTP_FROM` | Typebot | - | Sender, e.g. 'Typebot' <noreply@example.com> |
| `NEXT_PUBLIC_VIEWER_URL` | Typebot | - | Public URL where your bots are served (the Viewer service) |
| `POSTGRES_DB` | Postgres | typebot | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `PORT` | Viewer | 3000 | Port the viewer listens on - leave as is |
| `HOSTNAME` | Viewer | :: | Listen on IPv4 and IPv6 - leave as is |
| `DATABASE_URL` | Viewer | - | Postgres on the private network |
| `NEXTAUTH_URL` | Viewer | - | Public URL of the builder - update it with the builder's custom domain |
| `ENCRYPTION_SECRET` | Viewer | (secret) | Same key as the builder |
| `NEXT_PUBLIC_VIEWER_URL` | Viewer | - | Public URL of this viewer - set it to your custom domain after adding one, here and on Typebot |

## Configuration

- **Healthcheck:** `/api/auth/providers`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/healthz`

**Category:** Bots · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/typebot-production)
