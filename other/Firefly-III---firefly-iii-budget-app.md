# Deploy Firefly III on Railway

Track spending, budgets and accounts in your own private finance app.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firefly-iii-budget-app)

## About

![Firefly III logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/firefly-iii.svg)

Firefly III is an open source **personal finance manager**. It tracks every account you have, from checking and savings to credit cards, loans and cash, and helps you budget, categorize spending, set savings goals and see where your money goes. It uses double-entry bookkeeping under the hood, supports any currency, and automates the boring parts with rules, recurring transactions and bills. It is AGPL-3.0 licensed with about 25,200 GitHub stars, and v6.7.9 shipped in October 2026. This template runs Firefly III with PostgreSQL on Railway, secure cookies behind Railway's HTTPS proxy, a generated app key and cron token, and a volume for attachments. YNAB costs $14.99/month or $109/year. Firefly III on Railway costs about $5–10/month, and your financial data stays on your own server.

---

Budgeting apps want your bank login, your data and a yearly subscription. Firefly III keeps everything on a server you control, and nothing is shared with a third party unless you choose to connect an importer.

**Accounts of every kind.** Asset accounts, credit cards, loans, mortgages, debts, expense and revenue accounts, each with its own currency.

**Budgets.** Set budgets per period, see how much is left, and roll over or reset each month.

**Categories, tags and rules.** Categorize transactions by hand or let rules do it automatically based on description, amount, account or other fields. Rules can also set budgets, tags and notes.

**Bills and recurring transactions.** Track subscriptions and regular payments, and let Firefly III create recurring transactions on schedule.

**Piggy banks.** Save toward goals such as a holiday or an emergency fund and track progress.

**Reports and charts.** Monthly and yearly reports, budget and category breakdowns, net worth over time and income versus expenses.

**Search and filters.** A powerful search syntax finds transactions by amount, date, account, category, tag or description, and the same filters drive rule tests.

**Export anytime.** Export all transactions to CSV from the data export page, so your history is never locked in.

**Multi-currency.** Record transactions in any currency with exchange rates, which suits travelers and people with accounts abroad.

**API and importer.** A full REST API with personal access tokens, plus the separate Firefly III Data Importer for CSV files and supported bank connections.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Firefly III | `fireflyiii/core:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Initial database created on startup |
| `DATABASE_URL` | Postgres | - | Internal Postgres connection string |
| `POSTGRES_USER` | Postgres | (secret) | Default database superuser name |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres database user password |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public Postgres connection string |
| `TZ` | Firefly III | UTC | Application timezone |
| `PORT` | Firefly III | 8080 | HTTP server listening port |
| `APP_ENV` | Firefly III | production | Application environment mode |
| `APP_KEY` | Firefly III | - | 32-char encryption key for sessions |
| `APP_URL` | Firefly III | - | Public-facing application URL |
| `DB_HOST` | Firefly III | - | PostgreSQL hostname via Railway ref |
| `DB_PORT` | Firefly III | - | PostgreSQL port via Railway ref |
| `APP_DEBUG` | Firefly III | false | Disable debug output in production |
| `SITE_OWNER` | Firefly III | mail@example.com | Admin contact email address |
| `DB_DATABASE` | Firefly III | - | Database name via Railway ref |
| `DB_PASSWORD` | Firefly III | (secret) | Database password via Railway ref |
| `DB_USERNAME` | Firefly III | (secret) | Database user via Railway ref |
| `LOG_CHANNEL` | Firefly III | stack | Laravel log output destination |
| `MAIL_MAILER` | Firefly III | log | Mail driver (log = no email) |
| `CACHE_DRIVER` | Firefly III | file | Cache backend driver |
| `APP_LOG_LEVEL` | Firefly III | notice | Minimum log severity level |
| `COOKIE_SECURE` | Firefly III | true | Enforce HTTPS-only cookies |
| `DB_CONNECTION` | Firefly III | pgsql | Database driver type |
| `SESSION_DRIVER` | Firefly III | file | Session storage driver |
| `COOKIE_SAMESITE` | Firefly III | lax | Cookie SameSite attribute |
| `TRUSTED_PROXIES` | Firefly III | * | Trust Railway's TLS-terminating proxy |
| `DEFAULT_LANGUAGE` | Firefly III | en_US | Default UI language for users |
| `STATIC_CRON_TOKEN` | Firefly III | (secret) | Token for cron endpoint auth |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'mkdir -p /var/www/html/storage/framework/views/twig /var/www/html/storage/framework/cache/data /var/www/html/storage/framework/sessions /var/www/html/storage/logs && chmod -R 777 /var/www/html/storage && (sleep 90; chmod -R 777 /var/www/html/storage) & exec docker-php-serversideup-entrypoint /init'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage/upload`

**Category:** Other

[View on Railway →](https://railway.com/deploy/firefly-iii-budget-app)
