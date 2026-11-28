# Deploy ChatGPT UI on Railway

Multi-user ChatGPT web client with Django admin and Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chatgpt-ui)

## About

[ChatGPT UI](https://github.com/WongSaang/chatgpt-ui) is an open-source, multi-user ChatGPT-style web client. Users sign in, keep their conversation history in a database, save prompts, upload documents for embedding, and optionally use web search, while an administrator manages users, models, API keys and feature switches from a Django admin panel.

This template runs the official upstream Docker images as four services:
- **client**: the Nuxt web frontend (wongsaang/chatgpt-ui-client), public domain on port 80. It proxies /api to the backend over private networking.
- **backend-web-server**: the upstream nginx image (wongsaang/chatgpt-ui-web-server), public domain on port 80. It serves the Django admin at /admin and its static files, and proxies everything else to the WSGI server.
- **backend-wsgi-server**: the Django + Gunicorn API (wongsaang/chatgpt-ui-wsgi-server), private only.
- **Postgres**: stores users, conversations, settings and the OpenAI API key, on a persistent volume.

Generated secrets: the Django SECRET_KEY (DJANGO_SECRET_KEY, used to sign login tokens) and the first administrator password (DJANGO_SUPERUSER_PASSWORD).

Authentication: every chat API call requires a signed-in user. Public self-registration is OFF by default (OPEN_REGISTRATION=False), so only the administrator and users the administrator creates can sign in.

**After deploy:**
1. Open the backend-wsgi-server service, Variables tab, and copy DJANGO_SUPERUSER_PASSWORD. The username is admin (DJANGO_SUPERUSER_USERNAME).
2. Open the backend-web-server public domain at https://YOUR-RAILWAY-DOMAIN/admin and sign in as admin.
3. In the admin go to Chat, Settings, and set the value of openai_api_key to your OpenAI API key (create it if it is missing). Without a key the app runs but cannot answer chats.
4. Create accounts for your users under Users in the admin, or set OPEN_REGISTRATION to True on backend-wsgi-server if you want open sign-up.
5. Open the client public domain and sign in. That is the chat app your users use.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| backend-wsgi-server | `wongsaang/chatgpt-ui-wsgi-server:v2.5.2` | Worker |
| client | `wongsaang/chatgpt-ui-client:v2.5.9` | Web service |
| backend-web-server | `wongsaang/chatgpt-ui-web-server:v2.5.2` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | backend-wsgi-server | 8000 | Port Gunicorn listens on inside the private network. |
| `DEBUG` | backend-wsgi-server | False | Django debug mode. Keep False in production. |
| `DB_URL` | backend-wsgi-server | - | Database connection URL for Django (Postgres private URL). |
| `APP_DOMAIN` | backend-wsgi-server | - | Comma-separated public domains trusted for CSRF (admin and client). |
| `SERVER_WORKERS` | backend-wsgi-server | 2 | Number of Gunicorn worker processes. |
| `WORKER_TIMEOUT` | backend-wsgi-server | 180 | Seconds before a silent Gunicorn worker is restarted (long chat responses). |
| `DJANGO_SECRET_KEY` | backend-wsgi-server | (secret) | Generated Django secret key; signs login tokens. Replaces upstream's public hard-coded key. |
| `OPEN_REGISTRATION` | backend-wsgi-server | False | Allow public self-registration (True/False). Applied on every start; False means only the admin creates users. |
| `DJANGO_SUPERUSER_EMAIL` | backend-wsgi-server | admin@example.com | Email of the first administrator. |
| `DJANGO_SUPERUSER_PASSWORD` | backend-wsgi-server | (secret) | Generated password of the first administrator. Use it to sign in at /admin. |
| `DJANGO_SUPERUSER_USERNAME` | backend-wsgi-server | (secret) | Username of the first administrator, created on first start. |
| `ACCOUNT_EMAIL_VERIFICATION` | backend-wsgi-server | none | Email verification on signup: none, optional or mandatory (mandatory needs EMAIL_* SMTP variables). |
| `PORT` | client | 80 | Port the Nuxt frontend listens on. |
| `SERVER_DOMAIN` | client | - | Private URL of the backend nginx that /api requests are proxied to. |
| `DEFAULT_LOCALE` | client | en | Default interface language (for example en, zh-CN). |
| `NUXT_PUBLIC_APP_NAME` | client | ChatGPT UI | Application name shown in the browser title and header. |
| `NUXT_PUBLIC_TYPEWRITER` | client | false | Enable the typewriter effect for streamed answers (true/false). |
| `PORT` | backend-web-server | 80 | Port nginx listens on (serves /admin and static files). |
| `BACKEND_URL` | backend-web-server | - | Private URL nginx proxies API and admin requests to. |
| `BACKEND_HOST` | backend-web-server | - | Private hostname of the WSGI backend; nginx waits for it to resolve before starting. |
| `NGINX_ENTRYPOINT_QUIET_LOGS` | backend-web-server | 1 | Silence the nginx image's startup script logs. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `/bin/sh -c 'sed -i "s/^SECRET_KEY = .*/SECRET_KEY = os.environ[\"DJANGO_SECRET_KEY\"]/" chatgpt_ui_server/settings.py && python manage.py migrate && (python manage.py createsuperuser --no-input || true) && python manage.py shell -c "from chat.models import Setting; Setting.objects.update_or_create(name=\"open_registration\", defaults={\"value\": \"$OPEN_REGISTRATION\"})" && exec gunicorn chatgpt_ui_server.wsgi --workers=$SERVER_WORKERS --timeout $WORKER_TIMEOUT --bind [::]:$PORT --access-logfile -'`
- **Healthcheck:** `/admin/login/`
- **Healthcheck:** `/account/signin`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'until nslookup $BACKEND_HOST >/dev/null 2>&1; do echo "waiting for $BACKEND_HOST"; sleep 3; done; exec /docker-entrypoint.sh nginx -g "daemon off;"'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/chatgpt-ui)
