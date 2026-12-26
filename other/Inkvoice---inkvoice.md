# Deploy Inkvoice on Railway

Open-source invoicing for freelancers and small teams

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/inkvoice)

## About

Inkvoice is open-source (MIT) invoicing software for freelancers and small teams. Send invoices and quotes, get paid online with Stripe and PayPal, track expenses and run reports. It runs as one small container and keeps all your data in one SQLite file that you own.

This template runs the official Inkvoice image, published by the maintainers, with a persistent volume for the database. Railway generates the admin password and the signing secret for you, and database migrations run at startup.

After the deploy finishes, open the public URL and sign in as `admin`. The password is the value of `ADMIN_PASS` in the service's **Variables** tab. It is only used to create the first account, so change your password in the app, not in the variable.

Good to know:

- **Email is optional.** Without it you can still create invoices and share them by link. To send invoices by email, fill in the `SMTP_` variables. Railway allows outbound SMTP on the Pro plan and above only.
- **Custom domain:** after you add one, set `PUBLIC_BASE_URL` to its https address, so that invoice links use it.
- **Updates:** change the image tag to the newest release, or turn on image auto updates in the service settings. Back up the volume first.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Inkvoice | `ghcr.io/pigontech/inkvoice:0.9.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the app listens on. Keep 3000. |
| `SMTP_FROM` | - | Sender email address. |
| `SMTP_HOST` | - | Optional. SMTP server for sending invoices by email. Needs the Railway Pro plan. |
| `SMTP_PASS` | - | SMTP password. |
| `SMTP_PORT` | 587 | SMTP port, 587 by default. |
| `SMTP_USER` | (secret) | SMTP username. |
| `ADMIN_PASS` | - | Password of the first admin account. Only used on the first start; change it later in the app. |
| `ADMIN_USER` | (secret) | Username of the first admin account. Only used on the first start. |
| `JWT_SECRET` | (secret) | Signs the sessions and encrypts the keys of two-factor authentication. Keep it: a new value signs everyone out and app codes stop working. |
| `SMTP_SECURE` | false | Set to true for port 465. |
| `TRUST_PROXY` | x-real-ip | Where Railway puts the visitor's address, used for the sign-in limit. Keep x-real-ip on Railway. |
| `COOKIE_SECURE` | true | Sends cookies over https only. Keep true on Railway. |
| `PUBLIC_BASE_URL` | - | Public https address used in invoice links, emails and payment return URLs. Change it when you add a custom domain. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/inkvoice)
