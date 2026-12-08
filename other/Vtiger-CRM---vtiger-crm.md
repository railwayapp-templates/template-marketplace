# Deploy Vtiger CRM on Railway

Open-source CRM for sales, support and marketing, with MySQL

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vtiger-crm)

## About

Vtiger CRM is an open-source customer relationship management system. It covers sales (leads, contacts, organizations, opportunities, quotes and invoices), marketing campaigns, customer support tickets, a calendar, reports, dashboards and workflow automation. This template deploys Vtiger CRM 8.4, the latest open-source release, with MySQL. It installs itself, so there is no setup wizard to complete.

This template runs Vtiger CRM 8.4 on Apache and PHP 8.2, with a MySQL 8.4 database. On the first deploy it downloads the official Vtiger release, checks it, and runs the installer for you. The first deploy takes about 3–4 minutes; later deploys take about 30 seconds. The CRM's files and your uploads are kept on a volume and your data in MySQL, so everything survives restarts and redeploys. A public URL is generated automatically and Vtiger follows it, even if you later add your own domain.

After deploying:

1. Open the public URL of the Vtiger CRM service.
2. Log in as user **admin** with the password in the `ADMIN_PASSWORD` variable of the Vtiger CRM service.
3. Change the password and the admin email under My Preferences. Vtiger then asks for your company details and preferred modules.

Before the first deploy, you can optionally set `ADMIN_EMAIL`, `CURRENCY` (as named in Vtiger, for example `Euro`) and `TIMEZONE` (for example `Europe/Rome`). They only apply at the first install.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8.4` | Database |
| Vtiger CRM | `debian:bookworm-20261123-slim` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQLHOST` | MySQL | - | Railway Private Domain Name. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | URL to connect to MySQL. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used for Data panel. |
| `MYSQL_DATABASE` | MySQL | vtiger | Database to be created on image startup. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL DB. |
| `PORT` | Vtiger CRM | 8080 | Port Apache listens on. Keep it equal to the domain port. |
| `DB_HOST` | Vtiger CRM | - | MySQL host, taken from the MySQL service. |
| `DB_NAME` | Vtiger CRM | - | MySQL database, taken from the MySQL service. |
| `DB_PORT` | Vtiger CRM | - | MySQL port, taken from the MySQL service. |
| `DB_USER` | Vtiger CRM | (secret) | MySQL user, taken from the MySQL service. |
| `CURRENCY` | Vtiger CRM | USA, Dollars | Base currency at first install, as named in Vtiger's list (for example Euro). |
| `TIMEZONE` | Vtiger CRM | UTC | Timezone at first install (for example Europe/Rome). |
| `ADMIN_EMAIL` | Vtiger CRM | admin@example.com | Admin email, set at first install. |
| `DB_PASSWORD` | Vtiger CRM | (secret) | MySQL password, taken from the MySQL service. |
| `VTIGER_SETUP` | Vtiger CRM | # Vtiger CRM for Railway: boot-time setup.
# Runs on Debian's official image (debian:bookworm-slim) as root.
# First boot: downloads packages and Vtiger onto the volume and installs the CRM (about 3 minutes).
# Later boots reuse the volume (about 20 seconds).
set -euo pipefail

VTIGER_VERSION=8.4.0
VTIGER_MD5=360f394f5f7ffabc89eaca05b18523f9
VTIGER_URL="https://sourceforge.net/projects/vtigercrm/files/vtiger%20CRM%20${VTIGER_VERSION}/Core%20Product/vtigercrm${VTIGER_VERSION}.tar.gz/download"
PHPV=8.2
APT_PACKAGES="apache2 libapache2-mod-php$PHPV php$PHPV-mysql php$PHPV-imap php$PHPV-curl php$PHPV-gd php$PHPV-mbstring php$PHPV-xml php$PHPV-zip php$PHPV-intl php$PHPV-bcmath ca-certificates curl"

D="${VTIGER_DATA:-/data}"     # the Railway volume
APP="$D/vtigercrm"            # Vtiger code, config and uploaded files
C="$D/.cache"                 # apt cache
PORT="${PORT:-8080}"
log() { echo "[vtiger] $*"; }

for v in DB_HOST DB_USER DB_PASSWORD DB_NAME; do
  [ -n "${!v:-}" ] || { log "ERROR: variable $v is missing (it should point at the MySQL service)."; exit 1; }
done

# --- System packages (cached .debs and package lists on the volume) -----------
mkdir -p "$C/apt/archives/partial" "$C/apt/lists/partial"
APT_OPTS=(-o Dir::Cache::Archives="$C/apt/archives" -o Dir::State::Lists="$C/apt/lists" -o APT::Sandbox::User=root)
export DEBIAN_FRONTEND=noninteractive
log "Installing Apache and PHP $PHPV"
if ! apt-get install -y --no-install-recommends --no-download "${APT_OPTS[@]}" $APT_PACKAGES >/tmp/apt.log 2>&1; then
  log "First boot (or package update): downloading packages"
  apt-get update "${APT_OPTS[@]}" >/tmp/apt.log 2>&1 || { cat /tmp/apt.log; exit 1; }
  apt-get install -y --no-install-recommends "${APT_OPTS[@]}" $APT_PACKAGES >>/tmp/apt.log 2>&1 || { tail -30 /tmp/apt.log; exit 1; }
fi

# --- Recover from an interrupted first install -------------------------------
# The marker is written only after a complete install. Without it, a configured
# config.inc.php means the install was cut off (for example by a redeploy): start over.
MARKER="$D/.vtiger-installed"
wait_mysql() {
  log "Waiting for MySQL at $DB_HOST"
  for i in $(seq 1 60); do
    php -r '$c=@mysqli_connect(getenv("DB_HOST"),getenv("DB_USER"),getenv("DB_PASSWORD"),getenv("DB_NAME"),(int)(getenv("DB_PORT")?:3306)); exit($c?0:1);' && return 0
    sleep 3
  done
  log "ERROR: cannot reach MySQL"; exit 1
}
if [ ! -f "$MARKER" ] && grep -q "^\$dbconfig\['db_server'\] = '[^_]" "$APP/config.inc.php" 2>/dev/null; then
  log "A previous install did not finish: removing it and starting over"
  wait_mysql
  php -r '$c=mysqli_connect(getenv("DB_HOST"),getenv("DB_USER"),getenv("DB_PASSWORD"),getenv("DB_NAME"),(int)(getenv("DB_PORT")?:3306));
    $c->query("SET FOREIGN_KEY_CHECKS=0"); $r=$c->query("SHOW TABLES");
    while($t=$r->fetch_row()) $c->query("DROP TABLE `".$t[0]."`");'
  rm -rf "$APP"
fi

# --- Vtiger code (downloaded once, kept on the volume) -------------------------
if [ ! -f "$APP/index.php" ]; then
  log "Downloading Vtiger CRM $VTIGER_VERSION"
  curl -fsSL --retry 5 --retry-delay 3 -o /tmp/vtiger.tgz "$VTIGER_URL"
  echo "$VTIGER_MD5  /tmp/vtiger.tgz" | md5sum -c - >/dev/null || { log "ERROR: download checksum mismatch"; exit 1; }
  rm -rf "$D/vtigercrm.tmp" && mkdir -p "$D/vtigercrm.tmp"
  tar -xzf /tmp/vtiger.tgz -C "$D/vtigercrm.tmp" --strip-components=1
  rm -f /tmp/vtiger.tgz
  chown -R www-data:www-data "$D/vtigercrm.tmp"
  mv "$D/vtigercrm.tmp" "$APP"
fi

# --- PHP and Apache configuration ---------------------------------------------
cat > /etc/php/$PHPV/apache2/conf.d/90-vtiger.ini <<'EOF'
memory_limit = 512M
max_execution_time = 600
max_input_time = 600
max_input_vars = 10000
post_max_size = 64M
upload_max_filesize = 64M
display_errors = Off
log_errors = On
error_reporting = E_ERROR & ~E_NOTICE & ~E_DEPRECATED & ~E_STRICT
output_buffering = On
short_open_tag = Off
date.timezone = UTC
EOF
cp /etc/php/$PHPV/apache2/conf.d/90-vtiger.ini /etc/php/$PHPV/cli/conf.d/90-vtiger.ini

# Health check page: Vtiger redirects any request whose host differs from site_URL,
# and Railway's health checker uses its own host, so check PHP and MySQL here instead.
mkdir -p /opt/health
cat > /opt/health/healthz.php <<'EOF'
<?php
$c = @mysqli_connect(getenv('DB_HOST'), getenv('DB_USER'), getenv('DB_PASSWORD'), getenv('DB_NAME'), (int)(getenv('DB_PORT') ?: 3306));
http_response_code($c ? 200 : 503);
echo $c ? "ok\n" : "database unreachable\n";
EOF

echo "Listen $PORT" > /etc/apache2/ports.conf
cat > /etc/apache2/sites-available/000-default.conf <<EOF
<VirtualHost *:$PORT>
  Alias /healthz /opt/health/healthz.php
  <Directory /opt/health>
    Require all granted
  </Directory>
  PassEnv DB_HOST DB_PORT DB_USER DB_PASSWORD DB_NAME
  DocumentRoot $APP
  <Directory $APP>
    Options -Indexes +FollowSymLinks
    AllowOverride All
    Require all granted
  </Directory>
  SetEnvIf X-Forwarded-Proto https HTTPS=on
  ErrorLog /proc/self/fd/2
  CustomLog /proc/self/fd/1 "%{X-Forwarded-For}i %r %>s %b"
</VirtualHost>
EOF
echo "ServerName localhost" > /etc/apache2/conf-available/servername.conf
a2enconf -q servername >/dev/null
a2dismod -q -f mpm_event >/dev/null 2>&1 || true
a2enmod -q mpm_prefork rewrite headers >/dev/null
[ -f "$APP/.htaccess" ] || cp "$APP/htaccess.txt" "$APP/.htaccess"

PUBLIC_URL="http://localhost:$PORT/"
[ -n "${RAILWAY_PUBLIC_DOMAIN:-}" ] && PUBLIC_URL="https://$RAILWAY_PUBLIC_DOMAIN/"

# --- First-run install (unattended) -------------------------------------------
installed() { grep -q "^\$dbconfig\['db_server'\] = '[^_]" "$APP/config.inc.php" 2>/dev/null; }
if [ ! -f "$MARKER" ]; then
  [ -n "${ADMIN_PASSWORD:-}" ] || { log "ERROR: set the ADMIN_PASSWORD variable."; exit 1; }
  wait_mysql
  log "Installing Vtiger (about 2 minutes)"
  # Listen only inside the container while installing, so Railway's health check
  # (and visitors) cannot reach the half-installed app.
  echo "Listen 127.0.0.1:$PORT" > /etc/apache2/ports.conf
  apachectl start
  for i in $(seq 1 30); do curl -fs -o /dev/null "http://127.0.0.1:$PORT/index.php?module=Install&view=Index" && break; sleep 1; done
  J=/tmp/vt.cookies; B="http://127.0.0.1:$PORT/index.php"
  tok() { grep -o "csrfMagicToken = \"[^\"]*\"" "$1" | head -1 | cut -d'"' -f2; }
  curl -fs -c $J -b $J -o /tmp/s4.html "$B?module=Install&view=Index&mode=Step4"
  T=$(tok /tmp/s4.html)
  curl -fs -c $J -b $J -o /tmp/s5.html "$B" \
    --data-urlencode "__vtrftk=$T" -d module=Install -d view=Index -d mode=Step5 -d db_type=mysqli \
    --data-urlencode "db_hostname=$DB_HOST:${DB_PORT:-3306}" --data-urlencode "db_username=$DB_USER" \
    --data-urlencode "db_password=$DB_PASSWORD" --data-urlencode "db_name=$DB_NAME" \
    --data-urlencode "password=$ADMIN_PASSWORD" --data-urlencode "retype_password=$ADMIN_PASSWORD" \
    --data-urlencode "firstname=${ADMIN_FIRSTNAME:-}" --data-urlencode "lastname=${ADMIN_LASTNAME:-Administrator}" \
    --data-urlencode "admin_email=${ADMIN_EMAIL:-admin@example.com}" --data-urlencode "currency_name=${CURRENCY:-USA, Dollars}" \
    --data-urlencode "dateformat=${DATE_FORMAT:-yyyy-mm-dd}" --data-urlencode "timezone=${TIMEZONE:-UTC}"
  AK=$(grep -o 'name="auth_key" value="[^"]*"' /tmp/s5.html | head -1 | cut -d'"' -f4)
  [ -n "$AK" ] || { log "ERROR: installer rejected the settings:"; sed -e 's/<[^>]*>//g' /tmp/s5.html | grep -iE "error|fail|unable|denied" | head -5; apachectl stop; exit 1; }
  T=$(tok /tmp/s5.html)
  curl -fs -c $J -b $J -o /tmp/s7.html --max-time 1200 "$B" \
    --data-urlencode "__vtrftk=$T" -d module=Install -d view=Index -d mode=Step7 --data-urlencode "auth_key=$AK" \
    -d myname= -d myemail= -d industry=
  apachectl stop; sleep 2
  rm -f $J /tmp/s4.html /tmp/s5.html /tmp/s7.html
  installed || { log "ERROR: install did not finish"; exit 1; }
  chown -R www-data:www-data "$APP"
  touch "$MARKER"
  echo "Listen $PORT" > /etc/apache2/ports.conf
  log "Install complete. Log in as user 'admin' with the ADMIN_PASSWORD variable."
fi

# --- Every boot: keep the public URL in step with the Railway domain ----------
sed -i "s#^\$site_URL = .*#\$site_URL = '$PUBLIC_URL';#" "$APP/config.inc.php"

# --- Scheduler (workflows, reminders, mail scanner): every 15 minutes ---------
(
  cd "$APP"
  while sleep 900; do su -s /bin/sh www-data -c "php -f vtigercron.php" >/dev/null 2>&1 || true; done
) &

log "Vtiger is ready at $PUBLIC_URL"
exec /usr/sbin/apache2ctl -D FOREGROUND
 | Boot script: installs Apache, PHP and Vtiger on the volume. Leave as is. |
| `ADMIN_PASSWORD` | Vtiger CRM | (secret) | Password for the user 'admin'. Used only for the first install; change it later in Vtiger. |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=256M --sql-mode=NO_ENGINE_SUBSTITUTION`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/bash -c 'eval "$VTIGER_SETUP"'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/vtiger-crm)
