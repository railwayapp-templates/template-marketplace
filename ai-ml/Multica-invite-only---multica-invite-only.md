# Deploy Multica (invite-only) on Railway

Task board for your team and its AI coding agents. Invite-only sign-up.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/multica-invite-only)

## About

Multica is a task board where your team assigns issues to AI coding agents, such as Claude Code and Codex, alongside people. Only the email you enter at deploy and the teammates you invite can sign up.

![Multica: your team and its AI coding agents on one board](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@85d603375f56af58b56a6dac61003a4be8543dfd/multica/banner.png)

Sign in at the Multica URL with that email. The 6-digit code comes by email once you add a Resend key (any plan), or from the Backend service's Deploy Logs. Invite teammates under Settings, Members.

### Connect an agent from your computer

1. Install an agent CLI such as Claude Code or Codex, then the Multica CLI. macOS or Linux:

```
curl -fsSL https://raw.githubusercontent.com/multica-ai/multica/main/scripts/install.sh | bash
```

Windows (PowerShell):

```
irm https://raw.githubusercontent.com/multica-ai/multica/main/scripts/install.ps1 | iex
```

2. Connect it to your server, with your Multica URL in both places. Your browser opens to sign in, then the daemon keeps running in the background:

```
multica setup self-host --server-url https://your-multica.up.railway.app --app-url https://your-multica.up.railway.app
```

3. Check that it found your agent CLIs: `multica daemon status`. Multica shows the same commands, with your URL filled in, under **Runtimes**, **Add a machine**.
4. In Multica, open **Agents**, create an agent on your computer's runtime, and assign it an issue.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Multica | `ghcr.io/multica-ai/multica-web:v0.13.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Backend | `ghcr.io/multica-ai/multica-backend:v0.13.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Multica | 3000 | - |
| `HOSTNAME` | Multica | :: | - |
| `REMOTE_API_URL` | Multica | - | Multica forwards /api, /auth, /uploads and the /ws WebSocket to the Backend over the private network. |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `PORT` | Backend | 8080 | - |
| `APP_ENV` | Backend | production | - |
| `JWT_SECRET` | Backend | (secret) | Generated. Signs sign-in sessions; changing it signs everyone out. |
| `ALLOW_SIGNUP` | Backend | false | false: only ALLOWED_EMAILS and invited teammates can create accounts. |
| `ALLOWED_EMAILS` | Backend | - | Your email address. Only the addresses listed here (comma-separated) can create an account; everyone else is refused. Teammates you invite from Multica can join too. |
| `RESEND_API_KEY` | Backend | (secret) | Optional. A Resend API key (resend.com, API Keys) emails the 6-digit sign-in codes and invitations. Works on every Railway plan (HTTPS, not SMTP). Leave empty and the codes appear in the Backend service's logs instead. |
| `LOCAL_UPLOAD_DIR` | Backend | /app/data/uploads | Attachments, kept on the Backend volume. |
| `RESEND_FROM_EMAIL` | Backend | Multica <onboarding@resend.dev> | Sender for sign-in codes. Resend's onboarding@resend.dev only delivers to the email of your own Resend account; to email teammates, verify your domain in Resend and use an address on it, e.g. Multica <noreply@yourdomain.com>. |
| `MULTICA_PUBLIC_URL` | Backend | - | The URL agent daemons and webhooks use: the Multica service's public domain, which also serves the API and WebSocket. |
| `MULTICA_VCS_SECRET_KEY` | Backend | (secret) | Generated. Encrypts saved Git provider, GitHub and Qoder tokens in the database. Keep it: without it those connections must be set up again. |
| `MULTICA_VCS_INTEGRATION_ENABLED` | Backend | true | - |
| `WORKSPACE_CREATION_ALLOWED_EMAILS` | Backend | - | Who can create workspaces: the same addresses as ALLOWED_EMAILS. Invited teammates join your workspaces. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/readyz`
- **Volume:** `/app/data/uploads`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/multica-invite-only)
