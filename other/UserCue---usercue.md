# Deploy UserCue on Railway

UserCue is a feedback home for your product.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/usercue)

## About

UserCue is a feedback board for your product. People post suggestions, vote, and comment. Your team triages the board, publishes a public roadmap, and writes a changelog that tells voters when their request ships. This template runs UserCue and PostgreSQL 17 on Railway.

The template deploys the published UserCue image and a PostgreSQL 17 database. Railway generates the encryption key, fills in the database URL, and sets the public address from the Railway domain. Attach a volume at `/data` so uploaded images survive redeploys. The first visit asks you to create the owner account. Email, sign-in providers, and captcha keys can be added later in Settings. Keep `SECRET_KEY` unchanged after the first deploy, or saved secrets can no longer be read.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| paddlewheel-inc/usercue | `ghcr.io/paddlewheel-inc/usercue` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SMTP_FROM` | paddlewheel-inc/usercue | - | Optional. From address for SMTP email. |
| `SMTP_HOST` | paddlewheel-inc/usercue | - | Optional. SMTP server, used only when Postbound is not configured. |
| `SMTP_PASS` | paddlewheel-inc/usercue | - | Optional. SMTP password. |
| `SMTP_PORT` | paddlewheel-inc/usercue | - | Optional. SMTP port. The default is 587. |
| `SMTP_USER` | paddlewheel-inc/usercue | (secret) | Optional. SMTP username. |
| `PUBLIC_URL` | paddlewheel-inc/usercue | - | The address people open, with https:// and no path. Used for sign-in callbacks, invitations, and email links. Turn on public networking so Railway can fill in the domain. If a custom domain is added later, change this to that domain. |
| `SECRET_KEY` | paddlewheel-inc/usercue | (secret) | Encrypts saved secrets, such as sign-in provider secrets, two-factor keys, email passwords, and webhook URLs. Railway generates this on deploy. It must stay the same afterwards, or those saved values can no longer be read. |
| `SMTP_SECURE` | paddlewheel-inc/usercue | - | Optional. Set to true for implicit TLS, usually port 465. The default is false. |
| `DATABASE_URL` | paddlewheel-inc/usercue | - | Postgres connection string. Railway fills this from the Postgres service in the template. |
| `LIVE_UPDATES` | paddlewheel-inc/usercue | - | Optional. Set to false only if live updates fail. The default is on, and pages then update over a WebSocket. |
| `COOKIE_SECURE` | paddlewheel-inc/usercue | true | Marks session cookies Secure. Railway serves the site over HTTPS, so this stays true. |
| `POSTBOUND_FROM` | paddlewheel-inc/usercue | - | Optional. From address for Postbound email, such as UserCue <noreply@example.com>. |
| `RESTORE_MAX_MB` | paddlewheel-inc/usercue | - | Optional. Largest backup an owner can restore, in MB. The default is 2048, and the maximum is 4000. |
| `USERCUE_DOMAIN` | paddlewheel-inc/usercue | - | Optional. Hostname only, such as feedback.example.com. Leave this empty when PUBLIC_URL is set. PUBLIC_URL takes priority. |
| `CAPTCHA_ACTIONS` | paddlewheel-inc/usercue | - | Optional. Comma-separated actions that always require a captcha: posts, comments, login, setup, or all. Useful for protecting the first owner setup page. |
| `CAPTCHA_PROVIDER` | paddlewheel-inc/usercue | - | Optional. Pin the captcha to recaptcha, hcaptcha, or altcha. When empty, Settings chooses, then reCAPTCHA, then hCaptcha, then ALTCHA. |
| `HCAPTCHA_SITE_KEY` | paddlewheel-inc/usercue | - | Optional. hCaptcha site key. Both hCaptcha keys are needed. |
| `POSTBOUND_API_KEY` | paddlewheel-inc/usercue | (secret) | Optional. Postbound API key for invite email. The settings page is the better place for this. |
| `TRUSTED_PROXY_IPS` | paddlewheel-inc/usercue | - | Optional. Comma-separated proxy addresses. Leave this empty unless you know the proxy addresses. UserCue only trusts addresses listed here when reading the visitor IP for rate limits. |
| `RECAPTCHA_SITE_KEY` | paddlewheel-inc/usercue | - | Optional. reCAPTCHA v2 site key. Both reCAPTCHA keys are needed. The built-in ALTCHA check needs no keys. Keys saved in Settings take priority. |
| `HCAPTCHA_SECRET_KEY` | paddlewheel-inc/usercue | (secret) | Optional. hCaptcha secret key. |
| `RECAPTCHA_SECRET_KEY` | paddlewheel-inc/usercue | (secret) | Optional. reCAPTCHA v2 secret key. |
| `DATABASE_TLS_KEY_EXCHANGE` | paddlewheel-inc/usercue | - | Optional. Leave this unset. The default auto is correct for Railway Postgres. hybrid-only requires a database certificate and will refuse a normal Railway connection. |
| `INTEGRATION_TLS_KEY_EXCHANGE` | paddlewheel-inc/usercue | - | Optional. Leave this unset. The default auto is correct. hybrid-only can break sign-in, email, and webhooks. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/usercue)
