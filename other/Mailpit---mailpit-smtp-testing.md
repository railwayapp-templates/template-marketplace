# Deploy Mailpit on Railway

Catch test emails over SMTP and inspect them in a web UI and REST API.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mailpit-smtp-testing)

## About

![Mailpit logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/mailpit.svg)

Mailpit is an open source **email testing tool**. It runs a fake SMTP server that accepts every message your app sends and shows it in a web inbox instead of delivering it, so you can check sign-up emails, password resets and newsletters without spamming real people. It adds an HTML compatibility checker, a link checker, a REST API for automated tests, tagging, webhooks and SMTP relay for releasing chosen messages. It is MIT licensed with about 10,900 GitHub stars, and v1.33.1 shipped in November 2026. It is the actively maintained successor to MailHog. This template runs it on Railway with a volume for the message store, a generated password on the web UI and API, and required SMTP credentials so only your services can send to it. Mailtrap's paid Email Sandbox plans start around $17/month. Mailpit on Railway costs about $5/month.

---

Every app that sends email needs a safe place to send it during development, staging and CI. Pointing staging at a real mail provider risks emailing customers, and reading raw SMTP logs is painful. Mailpit gives each environment a shared inbox that looks like a real mail client.

**A full inbox UI.** View formatted HTML, the highlighted HTML source, plain text, headers, the raw message and attachments. New mail appears instantly over web sockets, with optional browser notifications. Toggle mobile and tablet previews to see responsive layouts.

**HTML check.** Mailpit scores your HTML and CSS against the support tables of popular mail clients, and lists which features will break in Outlook, Gmail or Apple Mail.

**Link check.** Test every link and linked image in a message and see which ones return errors.

**Search and tags.** Search by sender, recipient, subject, content or date. Tag messages by hand, with filters, or automatically through plus addressing such as `test+signup@example.com`.

**REST API.** List, search, read, tag and delete messages from code. End-to-end tests can trigger a password reset, fetch the email over the API, and follow the link inside.

**Release and relay.** Configure an upstream SMTP server and release a captured message to a real address, with an allowlist of accepted recipients for safety.

**Chaos testing.** Make the SMTP server return errors on purpose to test how your app handles failures and retries.

**Webhooks.** Post a JSON notification to your own URL for every received message.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mailpit | `axllent/mailpit:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8025 | Web interface and REST API port |
| `MP_UI_AUTH` | - | Basic auth for inbox, API, metrics |
| `MP_DATABASE` | /data/mailpit.db | SQLite message store on the volume |
| `MP_SMTP_AUTH` | - | Credentials every SMTP sender must present |
| `MP_MAX_MESSAGES` | 5000 | Messages retained before pruning oldest |
| `MP_ENABLE_PROMETHEUS` | true | Serve /metrics behind basic auth |
| `MP_SMTP_AUTH_ALLOW_INSECURE` | true | Allow SMTP auth on the unencrypted private listener |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mailpit-smtp-testing)
