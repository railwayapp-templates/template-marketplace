# Deploy Wealthfolio on Railway

Private personal finance tracker: investments, net worth, spending

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wealthfolio-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/wealthfolio-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=wealthfolio)

[Wealthfolio](https://github.com/wealthfolio/wealthfolio) is a private, local-first personal finance tracker. It follows your investment portfolio across brokers and accounts, along with net worth, income, dividends, contributions and spending. It fetches market prices for stocks, ETFs and crypto, charts performance over time, and runs simple retirement and savings simulations. You import activity from broker CSV files or enter it by hand, and the data stays in one SQLite database that you own. This template runs the official Wealthfolio 3.13.1 web edition on Railway with a persistent volume and a password login.

Deploy, wait for the green check, and open the Railway domain. Sign in with `WF_PASSWORD`, which is generated for you on the service's Variables tab. To choose your own password, change `WF_PASSWORD` and redeploy.

**Your data lives on the volume at `/data`:** one SQLite database per profile (`profiles/‹id›/app.db`), the profile list, and the encrypted vault for saved credentials (`secrets.json`). Redeploys, restarts and upgrades keep them. Back the volume up with Railway's volume backups.

**Keep `WF_SECRET_KEY` as it is.** It encrypts saved credentials, such as market-data provider keys, and signs logins. If you change it after the first boot, Wealthfolio can no longer read the credentials it saved.

**Custom domain:** add it in Settings > Networking, then set `WF_CORS_ALLOW_ORIGINS=https://money.example.com` (exactly what you type in the browser, no trailing slash) and redeploy.

**Optional extras**, set as variables:
- **Single sign-on** with any OpenID Connect provider (Authentik, PocketID, Authelia…): `WF_OIDC_ISSUER_URL`, `WF_OIDC_CLIENT_ID`, `WF_OIDC_CLIENT_SECRET`, `WF_OIDC_REDIRECT_URL`, and an allowlist in `WF_OIDC_ALLOWED_EMAILS`.
- **AI agent access (MCP):** `WF_MCP_ENABLED=true`, then create a personal access token in the app's settings.
- **Login lifetime:** `WF_AUTH_TOKEN_TTL_MINUTES`, set to 1440 (one day) by this template. Upstream's default is 60.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wealthfolio | [two-workspaces/wealthfolio](https://github.com/two-workspaces/wealthfolio) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8088 | Port Wealthfolio listens on. Do not change. |
| `WF_PASSWORD` | (secret) | Your login password, generated for you. Change it here and redeploy to set a new one. |
| `WF_SECRET_KEY` | (secret) | Master key that encrypts saved credentials and signs sessions. Generated for you; never change it after the first boot. |
| `WF_AUTH_TOKEN_TTL_MINUTES` | (secret) | Minutes a login stays valid. |

## Configuration

- **Healthcheck:** `/api/v1/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/wealthfolio-server)
