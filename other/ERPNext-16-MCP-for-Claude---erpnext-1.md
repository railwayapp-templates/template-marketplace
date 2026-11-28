# Deploy ERPNext 16 + MCP for Claude on Railway

Open-source ERP with built-in MCP for Claude: accounting, inventory, HR

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/erpnext-1)

## About

ERPNext is open-source ERP software built on the Frappe framework. It covers accounting, invoicing, inventory, sales and purchasing, manufacturing, projects, assets, CRM and HR in one system, with a web interface, a REST API and support for many countries' taxes and charts of accounts. It is a common alternative to Odoo, SAP Business One and NetSuite. ERPNext v16 also includes an MCP server, so Claude and other AI agents can work with your ERP data under a normal user login.

ERPNext runs several processes: a gunicorn web server, a socket.io realtime server, background workers, a scheduler and nginx. It stores data in MariaDB and uses Redis for cache and job queues. The site, with its database and Administrator account, must be created with `bench new-site` before anyone can log in, and every upgrade needs `bench migrate`. Frappe's compose files share one volume between all processes, which Railway doesn't allow.

This template runs Frappe's official ERPNext v16 image with MariaDB 11.8 and two Redis instances on Railway's private network. The web, realtime, worker, scheduler and nginx processes run in one service with the site volume. The site is created on first start with a generated Administrator password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis Queue | `redis:8.12` | Database |
| Redis Cache | `redis:8.12` | Database |
| MariaDB | `mariadb:11.8.9` | Database |
| ERPNext | `frappe/erpnext:v16.60.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis Queue | (secret) | Redis password (generated) |
| `REDIS_PASSWORD` | Redis Cache | (secret) | Redis password (generated) |
| `MARIADB_AUTO_UPGRADE` | MariaDB | 1 | Upgrade the system tables after a MariaDB image update |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | MariaDB root password (generated) |
| `PORT` | ERPNext | 8080 | Port nginx listens on inside the container |
| `DB_HOST` | ERPNext | - | MariaDB private host (auto-configured) |
| `DB_PORT` | ERPNext | 3306 | MariaDB port |
| `HOST_NAME` | ERPNext | - | Public URL used in emails, links and print formats. Change it when you add a custom domain |
| `SITE_NAME` | ERPNext | frontend | Internal Frappe site name. Don't change it after the first deploy |
| `REDIS_CACHE` | ERPNext | - | Redis cache URL (auto-configured) |
| `REDIS_QUEUE` | ERPNext | - | Redis queue and realtime URL (auto-configured) |
| `ADMIN_PASSWORD` | ERPNext | (secret) | Password of the Administrator account (generated). Used when the site is created on first start; change it later in ERPNext |
| `ERPNEXT_RUN_SH` | ERPNext | # ERPNext on Railway: runs as the frappe user. Configures the bench, creates the
# site on first start, migrates after an image upgrade, then starts every process.
set -eu
umask 0002
B=/home/frappe/frappe-bench
S="${SITE_NAME:-frontend}"
cd "$B"
log() { echo "erpnext-setup: $*"; }

rm -rf sites/assets && ln -s "$B/assets" sites/assets
ls -1 apps > sites/apps.txt
[ -f sites/common_site_config.json ] || echo '{}' > sites/common_site_config.json
bench set-config -g db_host "$DB_HOST" >/dev/null
bench set-config -gp db_port "$DB_PORT" >/dev/null
bench set-config -g redis_cache "$REDIS_CACHE" >/dev/null
bench set-config -g redis_queue "$REDIS_QUEUE" >/dev/null
bench set-config -g redis_socketio "$REDIS_QUEUE" >/dev/null
bench set-config -gp socketio_port 9000 >/dev/null

log "waiting for MariaDB at $DB_HOST:$DB_PORT"
wait-for-it -q -t 300 "$DB_HOST:$DB_PORT"

V="$(ls apps | while read -r a; do printf '%s=%s ' "$a" "$(sed -n 's/^__version__ = .\(.*\).$/\1/p' "apps/$a/$a/__init__.py" 2>/dev/null)"; done)"
if [ ! -f "sites/$S/.erpnext-installed" ]; then
  if [ -d "sites/$S" ] && bench --site "$S" list-apps 2>/dev/null | grep -q '^erpnext'; then
    log "site $S exists with ERPNext installed; marking it as set up"
    echo "$V" > "sites/$S/.erpnext-installed"
  elif [ -d "sites/$S" ]; then
    log "removing an unfinished site from an earlier start"
    bench drop-site "$S" --force --no-backup --db-root-username root --db-root-password "$DB_ROOT_PASSWORD" || rm -rf "sites/$S"
  fi
fi
if [ ! -f "sites/$S/.erpnext-installed" ]; then
  log "creating site $S with ERPNext (takes 3 to 6 minutes)"
  bench new-site "$S" --mariadb-user-host-login-scope='%' --admin-password "$ADMIN_PASSWORD" \
    --db-root-username root --db-root-password "$DB_ROOT_PASSWORD" --install-app erpnext --set-default
  echo "$V" > "sites/$S/.erpnext-installed"
  log "site created; log in as Administrator"
elif [ "$(cat "sites/$S/.erpnext-installed")" != "$V" ]; then
  log "image changed ($V), running migrate"
  bench --site "$S" migrate
  echo "$V" > "sites/$S/.erpnext-installed"
else
  log "site $S already set up, skipped"
fi
bench use "$S" >/dev/null
bench --site "$S" set-config host_name "${HOST_NAME:-}" >/dev/null
bench --site "$S" scheduler enable >/dev/null 2>&1 || bench --site "$S" enable-scheduler >/dev/null 2>&1 || true

log "starting web, websocket, worker, scheduler and nginx"
trap 'trap - TERM INT; kill 0 2>/dev/null; wait; exit 0' TERM INT
env/bin/gunicorn --chdir="$B/sites" --bind=127.0.0.1:8000 --threads="${GUNICORN_THREADS:-4}" \
  --workers="${GUNICORN_WORKERS:-2}" --worker-class=gthread --worker-tmp-dir=/dev/shm \
  --timeout=120 --preload frappe.app:application &
node apps/frappe/socketio.js &
bench worker --queue long,default,short &
bench schedule &
BACKEND=127.0.0.1:8000 SOCKETIO=127.0.0.1:9000 NGINX_LISTEN_PORT="${PORT:-8080}" \
  FRAPPE_SITE_NAME_HEADER="$S" nginx-entrypoint.sh 2>&1 | cat &  # pipe: nginx logs to /dev/stdout, which must belong to frappe
wait -n
log "a process exited; restarting the container"
kill 0 2>/dev/null || true
exit 1
 | Start script: configures the bench, creates the site on first start, migrates after an image upgrade, then runs web, websocket, worker, scheduler and nginx |
| `DB_ROOT_PASSWORD` | ERPNext | (secret) | MariaDB root password, used to create the site database (from the MariaDB service) |
| `GUNICORN_THREADS` | ERPNext | 4 | Threads per Gunicorn worker |
| `GUNICORN_WORKERS` | ERPNext | 2 | Gunicorn worker processes for the web server |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save '' --appendonly no --maxmemory 256mb --maxmemory-policy allkeys-lru"`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --skip-character-set-client-handshake --innodb-snapshot-isolation=OFF`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/bash -c 'printenv ERPNEXT_RUN_SH > /tmp/erpnext-run.sh; rm -rf /home/frappe/frappe-bench/sites/lost+found; [ "$(stat -c %U /home/frappe/frappe-bench/sites)" = frappe ] || chown -R frappe:root /home/frappe/frappe-bench/sites; exec runuser -u frappe -- bash /tmp/erpnext-run.sh'`
- **Healthcheck:** `/api/method/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/frappe/frappe-bench/sites`

**Category:** Other

[View on Railway →](https://railway.com/deploy/erpnext-1)
