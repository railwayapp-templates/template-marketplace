# Deploy Typebot on Railway

Self-hosted chatbot builder with a visual drag-and-drop editor

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/typebot-1)

## About

Typebot is an open-source chatbot builder: you assemble conversational flows in a drag-and-drop editor and publish them as a standalone page, an embedded widget or a chat bubble on your site. It handles branching logic, variables, input validation, payments and integrations, and collects every response for you to export.

Typebot is two applications, not one. The **builder** is the editor you log into; the **viewer** is the public runtime your visitors reach. They are deployed separately and given separate URLs, because the builder should sit behind your login while the viewer is meant to be open to the world. This template deploys both, along with Postgres for flows and results and Valkey for sessions. File uploads are off by default — see below for why, and how to switch them on.

### Read this before you deploy: how you log in

This is the part that catches people, so it is worth being blunt about.

Typebot has no username-and-password login and no default admin account. It only offers the sign-in methods whose credentials are set, so with none of the options below configured the builder deploys fine but shows **no way to sign in at all, including for you.** Set one before your first visit.

**Railway blocks outbound SMTP on the Free, Trial and Hobby plans**, so emailed magic links only work on Pro. You have two options:

1. **Sign in with GitHub or Google instead.** Set `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`, or `GOOGLE_AUTH_CLIENT_ID` and `GOOGLE_AUTH_CLIENT_SECRET`, and that provider appears on the sign-in page. This works on every plan, because it needs no email. Point the OAuth app's callback at `https:///api/auth/callback/github` (or `.../google`).
2. **Use email sign-in on a Pro plan.** Add `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` and `NEXT_PUBLIC_SMTP_FROM` (your sender address, such as `bot@yourdomain.com`) to the builder. Email sign-in only appears once `NEXT_PUBLIC_SMTP_FROM` is set. Transactional providers like Resend, SendGrid or Postmark all work.

Add `ADMIN_EMAIL` to the builder with the address you will sign in with — that account becomes the administrator and is exempt from workspace limits.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| builder | `baptistearno/typebot-builder:3.19.1` | Web service |
| valkey | `valkey/valkey:8.1-alpine` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| viewer | `baptistearno/typebot-viewer:3.19.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | builder | 3000 | - |
| `SCOPE` | builder | builder | - |
| `HOSTNAME` | builder | 0.0.0.0 | - |
| `DISABLE_SIGNUP` | builder | false | - |
| `GITHUB_CLIENT_ID` | builder | - | GitHub OAuth app client ID. Set this and the secret to sign in with GitHub instead of an emailed link. Callback URL: https://<your-domain>/api/auth/callback/github |
| `ENCRYPTION_SECRET` | builder | (secret) | - |
| `GITHUB_CLIENT_SECRET` | builder | (secret) | GitHub OAuth app client secret. |
| `GOOGLE_AUTH_CLIENT_ID` | builder | - | Google OAuth client ID for sign-in. Redirect URI: https://<your-domain>/api/auth/callback/google |
| `DEFAULT_WORKSPACE_PLAN` | builder | UNLIMITED | - |
| `GOOGLE_AUTH_CLIENT_SECRET` | builder | (secret) | Google OAuth client secret. |
| `NEXT_PUBLIC_BOT_FILE_UPLOAD_MAX_SIZE` | builder | 10 | - |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `PORT` | viewer | 3000 | - |
| `SCOPE` | viewer | viewer | - |
| `HOSTNAME` | viewer | 0.0.0.0 | - |
| `ENCRYPTION_SECRET` | viewer | (secret) | - |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/typebot-1)
