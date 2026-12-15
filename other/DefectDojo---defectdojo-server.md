# Deploy DefectDojo on Railway

OWASP vulnerability management: import scans, dedupe findings, track fixes

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/defectdojo-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/defectdojo-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=defectdojo)

[DefectDojo](https://github.com/DefectDojo/django-DefectDojo) is OWASP's open-source vulnerability management and DevSecOps platform: import results from more than 200 security tools (ZAP, Burp, Trivy, Semgrep, Snyk, Nessus, SonarQube, Dependency-Check and many more), deduplicate the findings across scans, track them per product and engagement with SLAs, risk acceptances and Jira sync, and report on them. This template runs the official images, pinned to a release, on their own Postgres and Redis, and creates your admin account on the first boot.

- **Yours from the first second.** The admin account is created from `DD_ADMIN_USER` and the generated `DD_ADMIN_PASSWORD` on the first boot. DefectDojo has no sign-up page, and the template never falls back to a default or log-printed password.
- **Four services.** DefectDojo (the web app with its API, which also applies migrations), a Worker (Celery with the beat scheduler: deduplication, SLA and alert jobs, Jira sync), Postgres and Redis. The CSS and JavaScript from upstream's nginx image are built into the web image and served by uWSGI, so there is no separate nginx service.
- **Files kept.** Uploaded files (finding images, attachments, risk acceptance proofs, threat models) sit on a volume on the DefectDojo service; everything else is in Postgres.
- **Secrets generated.** The Django secret key, the key that encrypts saved tool and Jira credentials, the admin password, and the Postgres and Redis passwords are generated at deploy. Upstream's compose file ships public defaults for the first two; the template refuses to start on them.
- **HTTPS-aware.** DefectDojo trusts Railway's proxy, so sign-in works over https with Secure cookies, and it only answers to your own host names.
- **A clear page instead of a crash loop.** If a secret is missing or short, the database or Redis address is malformed or unreachable, or the service has too little memory, the domain shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Worker | [two-workspaces/defectdojo](https://github.com/two-workspaces/defectdojo) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.12.2-alpine` | Database |
| DefectDojo | [two-workspaces/defectdojo](https://github.com/two-workspaces/defectdojo) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DD_ROLE` | Worker | worker | This service runs the Celery worker with the beat scheduler (deduplication, SLA and alert jobs, Jira sync); leave it at worker. |
| `DD_SITE_URL` | Worker | - | Site address for links in notifications; follows the DefectDojo service. |
| `DD_CACHE_URL` | Worker | - | Django cache on the bundled Redis (database 1); leave as is. |
| `DD_SECRET_KEY` | Worker | (secret) | Same secret key as the DefectDojo service; leave as is. |
| `DD_DATABASE_URL` | Worker | - | Postgres on the private network, the same database as the DefectDojo service; leave as is. |
| `DD_CELERY_BROKER_URL` | Worker | - | Celery task queue on the bundled Redis (database 0); leave as is. |
| `DD_CREDENTIAL_AES_256_KEY` | Worker | (secret) | Same credential key as the DefectDojo service; leave as is. |
| `POSTGRES_DB` | Postgres | defectdojo | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDIS_URL` | Redis | - | Connection URL on the private network. |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated. |
| `PORT` | DefectDojo | 8080 | Port uWSGI listens on; leave it at 8080. |
| `DD_ROLE` | DefectDojo | web | This service runs the web app (migrations, first admin, uWSGI); leave it at web. |
| `DD_SITE_URL` | DefectDojo | - | Address people open, used in links in notifications and reports. On a custom domain set https://your-domain. |
| `DD_CACHE_URL` | DefectDojo | - | Django cache on the bundled Redis (database 1); leave as is. |
| `DD_ADMIN_MAIL` | DefectDojo | admin@example.com | Email of the first admin account, first boot only. |
| `DD_ADMIN_USER` | DefectDojo | (secret) | User name of the first admin account, created on the first boot only. |
| `DD_SECRET_KEY` | DefectDojo | (secret) | Django secret key (sessions, password reset links); generated at deploy. Changing it signs everyone out. |
| `DD_DATABASE_URL` | DefectDojo | - | Postgres on the private network; wired to the bundled Postgres, leave as is. |
| `DD_ALLOWED_HOSTS` | DefectDojo | - | Host names DefectDojo answers to, comma-separated. Add your custom domain here; the Railway domain and the host of DD_SITE_URL are always allowed. |
| `DD_ADMIN_PASSWORD` | DefectDojo | (secret) | Password of the first admin account (12+ characters), generated at deploy and used on the first boot only. |
| `DD_CELERY_BROKER_URL` | DefectDojo | - | Celery task queue on the bundled Redis (database 0); leave as is. |
| `DD_CREDENTIAL_AES_256_KEY` | DefectDojo | (secret) | Encrypts saved tool and Jira credentials; generated at deploy. Changing it later makes saved credentials unreadable. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no --maxmemory 128mb --maxmemory-policy volatile-lru'`
- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/defectdojo-server)
