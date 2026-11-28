# Deploy Harvey on Railway

AI sales dashboard for prospecting, outreach, and reply review

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/harvey)

## About

Harvey is an autonomous sales workspace that discovers prospects, organizes company signals, drafts personalized outreach, and manages replies. Its browser dashboard brings pipeline review, approval queues, discovery tools, and usage visibility together. This single-container deployment provides a protected dashboard and persistent SQLite storage, ready for your own sales configuration.

Railway runs one prebuilt Docker image with HTTPS on port 5555 and a volume at `/app/data`. No PostgreSQL, Redis, source build, or separate frontend is required. The dashboard launches immediately; autonomous sales tasks require your own provider authentication, product training, and mailbox setup. The custom image derives from [Harvey upstream](https://github.com/ethanplusai/harvey) at commit `f851026f876dad9ea665f2164b5ef73d01432349`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| harvey | `xiaosong233/harvey-railway:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5555 | Fixed dashboard/API port; the generated public domain targets this port. |
| `IMAP_PORT` | 993 | Integer IMAP TLS port for user-configured mailbox access. |
| `SMTP_PORT` | 587 | Integer SMTP submission port. Mail-provider credentials are user-supplied after deployment. |
| `HARVEY_PUBLIC_URL` | - | HTTPS dashboard URL, resolved from this service's generated public domain. |
| `HARVEY_DASHBOARD_TOKEN` | (secret) | Dashboard bearer token. Copy its generated value from Railway Variables and paste into the Unlock form; no username is required. |
| `HARVEY_PUBLIC_DASHBOARD` | 1 | Opt-in public-dashboard mode for the custom Railway image; preserves bearer-token and same-origin checks. |
| `HUNTER_MONTHLY_SEARCHES` | 25 | Monthly Hunter discovery allowance; only used when the user supplies a real Hunter API key. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/harvey)
