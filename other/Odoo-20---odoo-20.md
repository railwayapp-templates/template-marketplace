# Deploy Odoo 20 on Railway

Open-source ERP and CRM: invoicing, inventory, sales; secured at deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/odoo-20)

## About

Odoo is open-source business software: CRM, sales, invoicing and accounting, inventory, purchase, manufacturing, projects, website, point of sale and more than 40 other apps that share one database. Odoo Community Edition is LGPL-licensed and is one of the most used self-hosted ERP systems. This template runs Odoo 20, the current major release, from the official image.

Odoo needs PostgreSQL, a volume for attachments (the filestore), and a database created with an administrator account before anyone can log in. A default Odoo container does none of that safely: the database manager at `/web/database/manager` is open to whoever finds the URL first, many setups ship with `admin` / `admin`, and Odoo 20 listens only on 127.0.0.1 unless told otherwise.

This template runs the official `odoo:20.0` image with PostgreSQL 18 on Railway's private network. The database and the administrator account are created on first start with a generated password, the database manager is switched off, and nothing has to be filled in before the deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Odoo | `odoo:20.0-20261102` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database (Odoo creates its own database, ODOO_DB) |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user. Not 'postgres': Odoo refuses to run as that user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `PORT` | Odoo | 8069 | Port Odoo listens on (HTTP and websocket, threaded mode) |
| `DB_HOST` | Odoo | - | Postgres private host (auto-configured) |
| `DB_PORT` | Odoo | - | Postgres port (auto-configured) |
| `DB_USER` | Odoo | (secret) | Postgres user (auto-configured; Odoo refuses the user 'postgres') |
| `ODOO_DB` | Odoo | odoo | Name of the Odoo database, created on first start. Don't change it after the first deploy |
| `SMTP_SSL` | Odoo | true | true to use STARTTLS for outgoing mail |
| `SMTP_PORT` | Odoo | 587 | Outgoing mail server port (587 when empty or not a number) |
| `SMTP_USER` | Odoo | (secret) | Outgoing mail server user |
| `EMAIL_FROM` | Odoo | - | Default From address for outgoing mail, e.g. odoo@example.com |
| `DB_PASSWORD` | Odoo | (secret) | Postgres password (auto-configured) |
| `ODOO_RUN_SH` | Odoo | # Odoo on Railway: runs as the odoo user. Writes the config, creates the database
# on first start, updates modules after an image upgrade, then starts Odoo.
set -eu
D=/var/lib/odoo
C=/tmp/odoo.conf
DB="${ODOO_DB:-odoo}"
log() { echo "odoo-setup: $*"; }
fail() { echo "odoo-setup: ERROR: $*" >&2; exit 1; }

case "$DB" in ""|*[!A-Za-z0-9_-]*) fail "ODOO_DB may contain only letters, digits, _ and -";; esac
[ "${#ODOO_ADMIN_PASSWORD}" -ge 8 ] || fail "ODOO_ADMIN_PASSWORD must be at least 8 characters"
[ "${#ODOO_MASTER_PASSWORD}" -ge 16 ] || fail "ODOO_MASTER_PASSWORD must be at least 16 characters"
[ "$DB_USER" != postgres ] || fail "Odoo refuses the database user 'postgres'; use another user"
export LC_ALL=C.UTF-8 PGHOST="$DB_HOST" PGPORT="$DB_PORT" PGUSER="$DB_USER" PGPASSWORD="$DB_PASSWORD"

umask 0077
{
  echo "[options]"
  echo "addons_path = /usr/lib/python3/dist-packages/odoo/addons"
  echo "data_dir = $D"
  echo "db_host = $DB_HOST"
  echo "db_port = $DB_PORT"
  echo "db_user = $DB_USER"
  echo "db_password = $DB_PASSWORD"
  echo "db_name = $DB"
  echo "dbfilter = ^$DB\$"
  echo "list_db = False"
  echo "admin_passwd = $ODOO_MASTER_PASSWORD"
  echo "http_interface = 0.0.0.0"
  echo "http_port = ${PORT:-8069}"
  echo "proxy_mode = True"
  echo "workers = 0"
  echo "max_cron_threads = ${ODOO_CRON_THREADS:-1}"
  echo "without_demo = True"
  if [ -n "${SMTP_SERVER:-}" ]; then
    P="${SMTP_PORT:-}"; case "$P" in ""|*[!0-9]*) P=587;; esac
    echo "smtp_server = $SMTP_SERVER"
    echo "smtp_port = $P"
    [ -n "${SMTP_USER:-}" ] && echo "smtp_user = $SMTP_USER"
    [ -n "${SMTP_PASSWORD:-}" ] && echo "smtp_password = $SMTP_PASSWORD"
    case "${SMTP_SSL:-}" in true|True|1|yes) echo "smtp_ssl = True";; esac
  fi
  [ -n "${EMAIL_FROM:-}" ] && echo "email_from = $EMAIL_FROM"
  true
} > "$C"
umask 0022
[ -n "${SMTP_SERVER:-}" ] && log "outgoing mail via $SMTP_SERVER" || log "SMTP_SERVER not set; Odoo starts without outgoing mail"

log "waiting for Postgres at $DB_HOST:$DB_PORT"
i=0
until pg_isready -q -d postgres; do
  i=$((i + 1)); [ "$i" -lt 150 ] || fail "Postgres not reachable after 300 s"
  sleep 2
done

q() { psql -X -q -t -A -v ON_ERROR_STOP=1 "$@"; }
BUILD="$(dpkg-query -W -f='${Version}' odoo)"
EXISTS="$(q -d postgres -c "select 1 from pg_database where datname = '$DB'")"
INSTALLED=""
if [ "$EXISTS" = 1 ]; then
  INSTALLED="$(q -d "$DB" -c "select 1 from pg_tables where tablename = 'ir_module_module'")"
  if [ "$INSTALLED" = 1 ]; then
    INSTALLED="$(q -d "$DB" -c "select 1 from ir_module_module where name = 'base' and state = 'installed'")"
  fi
fi

if [ "$INSTALLED" != 1 ]; then
  if [ "$EXISTS" = 1 ]; then
    TABLES="$(q -d "$DB" -c "select count(*) from pg_tables where schemaname = 'public'")"
    HAS_MOD="$(q -d "$DB" -c "select 1 from pg_tables where tablename = 'ir_module_module'")"
    if [ "$TABLES" != 0 ] && [ "$HAS_MOD" != 1 ]; then
      fail "database $DB exists and holds tables that are not Odoo's; refusing to touch it (set ODOO_DB to another name)"
    fi
    log "database $DB exists without a finished Odoo install (an interrupted first start); recreating it"
    dropdb --if-exists "$DB"
    rm -rf "$D/filestore/$DB"
  fi
  set -- --language "${ODOO_LANGUAGE:-en_US}"
  [ -n "${ODOO_COUNTRY:-}" ] && set -- "$@" --country "$ODOO_COUNTRY"
  case "${ODOO_WITH_DEMO:-false}" in true|True|1|yes) set -- "$@" --with-demo;; esac
  log "creating database $DB (Odoo $BUILD); admin login: ${ODOO_ADMIN_LOGIN:-admin}"
  odoo db -c "$C" init "$DB" --username "${ODOO_ADMIN_LOGIN:-admin}" --password "$ODOO_ADMIN_PASSWORD" "$@"
  if [ -n "${ODOO_INIT_MODULES:-}" ]; then
    log "installing $ODOO_INIT_MODULES"
    odoo -c "$C" -d "$DB" -i "$ODOO_INIT_MODULES" --stop-after-init --no-http
  fi
  q -d "$DB" -c "insert into ir_config_parameter (key, value) values ('railway.odoo_build', '$BUILD') on conflict (key) do update set value = excluded.value"
  log "database created; log in as ${ODOO_ADMIN_LOGIN:-admin} with ODOO_ADMIN_PASSWORD"
else
  OLD="$(q -d "$DB" -c "select value from ir_config_parameter where key = 'railway.odoo_build'")"
  if [ "$OLD" != "$BUILD" ]; then
    log "image changed (${OLD:-unknown} -> $BUILD), updating all modules"
    odoo -c "$C" -d "$DB" -u all --stop-after-init --no-http
    q -d "$DB" -c "insert into ir_config_parameter (key, value) values ('railway.odoo_build', '$BUILD') on conflict (key) do update set value = excluded.value"
  else
    log "database $DB already set up (Odoo $BUILD), skipped"
  fi
fi

log "starting Odoo on port ${PORT:-8069}"
exec odoo -c "$C"
 | Start script: writes the Odoo config, creates the database on first start, updates modules after an image upgrade, then starts Odoo (do not change) |
| `SMTP_SERVER` | Odoo | - | Outgoing mail server host. Empty: Odoo starts without outgoing mail (you can also add a server later under Settings > Technical) |
| `ODOO_COUNTRY` | Odoo | - | Country code of the main company, e.g. US, DE (sets currency and fiscal defaults). First start only |
| `ODOO_LANGUAGE` | Odoo | en_US | Language of the new database, e.g. en_US, de_DE, fr_FR. Used on first start only |
| `SMTP_PASSWORD` | Odoo | (secret) | Outgoing mail server password |
| `ODOO_WITH_DEMO` | Odoo | false | Load demo data into the new database (true/false). First start only |
| `ODOO_ADMIN_LOGIN` | Odoo | (secret) | Login of the administrator created on first start. Don't change it after the first deploy |
| `ODOO_CRON_THREADS` | Odoo | 1 | Threads running scheduled actions (emails, reminders, recurring jobs) |
| `ODOO_INIT_MODULES` | Odoo | - | Apps to install on first start, comma-separated, e.g. crm,sale_management,account,stock. Empty: install apps later from the Apps menu |
| `ODOO_ADMIN_PASSWORD` | Odoo | (secret) | Administrator password (generated). Set when the database is created on first start; change it later in Odoo (Preferences > Security) |
| `ODOO_MASTER_PASSWORD` | Odoo | (secret) | Odoo master password, admin_passwd (generated). The database manager is disabled, so it is only a second lock |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c 'printenv ODOO_RUN_SH > /tmp/odoo-run.sh; rm -rf /var/lib/odoo/lost+found; [ "$(stat -c %U /var/lib/odoo)" = odoo ] || chown -R odoo:odoo /var/lib/odoo; exec runuser -u odoo -- bash /tmp/odoo-run.sh'`
- **Healthcheck:** `/web/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/odoo`

**Category:** Other

[View on Railway →](https://railway.com/deploy/odoo-20)
