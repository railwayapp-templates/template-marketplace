# Deploy AureusERP on Railway

Aureus ERP: open-source ERP for accounting, inventory, CRM, HR and projects

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/aureus-erp)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/aureus-erp?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=aureuserp)

[AureusERP](https://github.com/aureuserp/aureuserp) (Aureus ERP) is an open-source ERP built on Laravel and FilamentPHP. One admin panel covers accounting and invoicing, sales and purchases, inventory, CRM, projects and timesheets, employees, time off and recruitment, and you install only the modules you need from its plugin manager. This template runs AureusERP 1.8.0 on Railway with its own MySQL database, uploads on a volume, the queue worker and scheduler running, and your admin account created on the first boot.

This is a community template, not made or supported by the AureusERP authors.

Deploy and open the Railway domain. The first boot creates the database, which takes a minute or two; a page says so and reloads by itself. Then sign in at `/admin` with `ADMIN_EMAIL` (set it to your email before deploying) and the generated `ADMIN_PASSWORD`, both on the AureusERP service's Variables tab. Change the password under your profile afterwards; the two variables are only used to create the account on the first boot.

**Why the admin is created for you:** AureusERP's own Docker image ships with an installed database and a fixed `admin@example.com` / `password` login. On a public address that is an open door, so this template throws that database away, installs a fresh one in the MySQL service and creates only the admin from your variables. There is no public sign-up; further users are added by the admin from the Users page.

**Modules:** a new server has the core only. Open Plugins in the admin panel and install what you need (Accounting, Invoices, Sales, Purchases, Inventory, CRM, Projects, Employees, Time Off, Recruitment, Website, Point of Sale and more). Installing a module creates its tables and takes from a few seconds to about a minute; a module's dependencies are installed with it. The Website and Blogs modules add a public site at the root address, with customer sign-up at `/register`: install them only if you want that. The `/pos` address answers with an error until the Point of Sale module is installed.

**Memory:** both services start on 0.5 GB: AureusERP then runs fewer web workers and works the queue every 15 seconds. Signing in, installing nine modules from the admin panel and creating records worked at that size in testing, with AureusERP at about 350 MB and MySQL at about 375 MB, so there is little room left; give each service 1 GB or more for real work. Under 400 MB AureusERP shows a "needs more memory" page instead of crashing.

**Email:** emails (password resets, invitations) are written to the service's Deploy Logs until you set up SMTP, so a forgotten admin password can still be reset by requesting a reset and opening the link from the logs. For real email add `MAIL_MAILER=smtp`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` and `MAIL_FROM_ADDRESS` as variables on the AureusERP service. Railway allows outbound SMTP on the Pro plan and above.

**Your data:** everything you enter is in the MySQL service's volume. Uploaded files (attachments, logos, product images) are on the AureusERP volume at `/var/www/aureuserp/storage`. Redeploys keep both. `APP_KEY` encrypts stored secrets and signs sessions: never change it after the first boot.

**Custom domain:** add it under the AureusERP service's Settings > Networking (port 80), set `APP_URL=https://erp.example.com` (no trailing slash) and redeploy.

**One instance only:** the scheduler and queue run inside the service, so don't scale it to more than one replica.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8.4.13` | Database |
| AureusERP | `ghcr.io/two-workspaces/aureuserp:92cfa00` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQL_USER` | MySQL | (secret) | Database user for AureusERP |
| `MYSQL_DATABASE` | MySQL | aureus | Database name |
| `MYSQL_PASSWORD` | MySQL | (secret) | Generated database password |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Generated root password, for backups and maintenance |
| `PORT` | AureusERP | 80 | Port nginx listens on; the Railway domain points here. Leave it at 80. |
| `APP_KEY` | AureusERP | - | Encrypts stored secrets and signs sessions. Generated; never change it after the first boot. |
| `APP_URL` | AureusERP | - | Address people reach AureusERP at, without a trailing slash. Set it to your custom domain when you add one. |
| `DB_HOST` | AureusERP | - | MySQL over the private network; leave as is. |
| `DB_PORT` | AureusERP | 3306 | MySQL port; leave as is. |
| `APP_NAME` | AureusERP | AureusERP | Name shown in the browser title and in emails. |
| `ADMIN_NAME` | AureusERP | Administrator | Display name of the admin account. Only used on the first boot. |
| `ADMIN_EMAIL` | AureusERP | admin@example.com | Email of the admin account, created on the first boot. It is the login: change it to yours before deploying. |
| `DB_DATABASE` | AureusERP | - | Database name, wired to the MySQL service; leave as is. |
| `DB_PASSWORD` | AureusERP | (secret) | Database password, wired to the MySQL service; leave as is. |
| `DB_USERNAME` | AureusERP | (secret) | Database user, wired to the MySQL service; leave as is. |
| `APP_CURRENCY` | AureusERP | USD | ISO code of the default company's currency (USD, EUR, GBP, INR...). Only used on the first boot; change it later in the app. |
| `APP_TIMEZONE` | AureusERP | UTC | Timezone for dates and scheduled jobs, for example Europe/Berlin. |
| `ADMIN_PASSWORD` | AureusERP | (secret) | Generated password for the admin account; copy it from here to sign in at /admin. Only used on the first boot. |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --datadir=/var/lib/mysql/data --performance-schema=OFF --skip-log-bin --innodb-buffer-pool-size=64M --table-open-cache=400 --table-definition-cache=400`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/aureuserp/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/aureus-erp)
