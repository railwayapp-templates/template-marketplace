# Deploy Odoo 20 + MCP on Railway

Odoo ERP/CRM with MCP for Claude and AI agents: invoicing, inventory, sales

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/odoo-20-mcp)

## About

Odoo is open-source business software: CRM, sales, invoicing and accounting, inventory, purchase, manufacturing and projects in one database. This template runs Odoo Community 20 with an MCP server, so Claude, Cursor and other AI agents can look up customers, leads, quotations, invoices and stock, and create or update records, through a protected endpoint. The agent works as its own restricted Odoo user, never as the administrator.

Odoo needs PostgreSQL, a volume for attachments and a database with an administrator before anyone can log in, and a default container leaves the database manager open. Odoo Community has no built-in MCP server, and the open-source Odoo MCP servers have no authentication of their own, so they must not be exposed directly.

This template runs the official `odoo:20.0` image with PostgreSQL 18, created and locked down at deploy. The MCP server ([mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)) runs privately and logs in to Odoo as a dedicated user it creates on first start. A small Caddy proxy is the only public MCP entry point and requires a generated token.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Token Proxy | `caddy:2.11.9-alpine` | Web service |
| Odoo | `odoo:20.0-20261102` | Web service |
| Odoo MCP | `ivnvxd/mcp-server-odoo:0.9.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database (Odoo creates its own database, ODOO_DB) |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user. Not 'postgres': Odoo refuses to run as that user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `PORT` | Token Proxy | 8080 | Port the proxy listens on; Railway routes the public domain and the healthcheck here |
| `MCP_URL` | Token Proxy | - | MCP endpoint for Claude, Cursor and other clients. Send the header Authorization: Bearer <PROXY_TOKEN> |
| `CADDYFILE` | Token Proxy | {
	admin off
	auto_https off
	persist_config off
}

:{$PORT} {
	handle /healthz {
		respond "ok" 200
	}

	handle /.well-known/* {
		respond 404
	}

	@pathtoken path /{$PROXY_TOKEN}/mcp /{$PROXY_TOKEN}/mcp/
	handle @pathtoken {
		rewrite * /mcp
		reverse_proxy {$UPSTREAM_URL} {
			flush_interval -1
			header_up -Authorization
		}
	}

	@authorized header_regexp Authorization "^[Bb][Ee][Aa][Rr][Ee][Rr] {$PROXY_TOKEN}$"
	handle @authorized {
		rewrite /mcp/ /mcp
		reverse_proxy {$UPSTREAM_URL} {
			flush_interval -1
			header_up -Authorization
		}
	}

	handle {
		header WWW-Authenticate "Bearer"
		respond "Unauthorized" 401
	}
} | Caddy configuration written to /etc/caddy/Caddyfile at every start. {$VAR} reads a variable of this service. Default: /healthz open, /.well-known/* 404, /<PROXY_TOKEN>/mcp accepted without a header (for claude.ai connectors), everything else needs the token, /mcp/ is rewritten to /mcp, responses are streamed (no buffering) |
| `PUBLIC_URL` | Token Proxy | - | Public HTTPS address of the proxy. Send requests here with the token |
| `PROXY_TOKEN` | Token Proxy | (secret) | Bearer token every request must send as 'Authorization: Bearer <token>' (generated, 48 letters and digits). Change it to rotate; letters and digits only, at least 32 |
| `UPSTREAM_URL` | Token Proxy | - | Private address of the service behind the proxy, e.g. http://${{App.RAILWAY_PRIVATE_DOMAIN}}:8000. The proxy forwards every authorized request there |
| `CONNECTOR_URL` | Token Proxy | - | URL for a claude.ai or Claude Desktop custom connector (no header field there): the token is part of the path. Keep it secret like the token |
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
| `PORT` | Odoo MCP | 8000 | Port of the MCP endpoint (/mcp) and of /health; Railway's healthcheck uses it |
| `ODOO_DB` | Odoo MCP | - | Odoo database (auto-configured) |
| `ODOO_URL` | Odoo MCP | - | Odoo private address (auto-configured) |
| `ODOO_USER` | Odoo MCP | (secret) | Login of the Odoo user the MCP server acts as. Created on first start as an internal user without admin rights |
| `ODOO_YOLO` | Odoo MCP | true | true: read and write within the MCP user's Odoo rights; read: read-only. (The server's 'standard' mode needs an Odoo addon this template doesn't install) |
| `MCP_SETUP_PY` | Odoo MCP | # Odoo MCP on Railway: makes sure the restricted Odoo user the MCP server logs in as
# exists, then grants it the groups in MCP_USER_GROUPS once each (a group of an app you
# install later is granted within 5 minutes; a group you remove in Odoo stays removed).
#   python setup.py once   -> wait for Odoo, create or repair the user, grant groups
#   python setup.py loop   -> grant groups of newly installed apps every 5 minutes
import os, sys, time, urllib.request, xmlrpc.client

URL = os.environ["ODOO_URL"].rstrip("/")
DB = os.environ["ODOO_DB"]
LOGIN = os.environ["ODOO_USER"]
PASSWORD = os.environ["ODOO_PASSWORD"]
NAME = os.environ.get("MCP_USER_NAME") or "MCP Agent"
ADMIN = os.environ.get("ODOO_ADMIN_LOGIN") or "admin"
ADMIN_PW = os.environ.get("ODOO_ADMIN_PASSWORD", "")
GROUPS = [g.strip() for g in os.environ.get("MCP_USER_GROUPS", "base.group_user").split(",") if g.strip()]
PARAM = "railway.mcp_granted_groups"


def log(msg):
    print(f"mcp-setup: {msg}", file=sys.stderr, flush=True)


def common():
    return xmlrpc.client.ServerProxy(f"{URL}/xmlrpc/2/common", allow_none=True)


def models():
    return xmlrpc.client.ServerProxy(f"{URL}/xmlrpc/2/object", allow_none=True)


def auth(login, pw):
    if not pw:
        return False
    try:
        return common().authenticate(DB, login, pw, {})
    except Exception as e:  # noqa: BLE001
        log(f"login check for {login} failed: {e}")
        return False


def wait_for_odoo(timeout=1800):
    t0 = time.time()
    while True:
        try:
            with urllib.request.urlopen(f"{URL}/web/health", timeout=10) as r:
                if r.status == 200:
                    common().version()
                    if auth(ADMIN, ADMIN_PW) or auth(LOGIN, PASSWORD):
                        return
                    # Odoo is up but neither login works yet: the database may still be created
        except Exception:  # noqa: BLE001
            pass
        if time.time() - t0 > timeout:
            sys.exit(f"mcp-setup: Odoo at {URL} did not accept the admin or {LOGIN} login within {timeout} s")
        time.sleep(10)


def grant_groups(uid):
    m = models()
    x = lambda model, method, *a, **kw: m.execute_kw(DB, uid, ADMIN_PW, model, method, list(a), kw)
    param = x("ir.config_parameter", "search_read", [["key", "=", PARAM]], fields=["value"], limit=1)
    granted = set(filter(None, (param[0]["value"] if param else "").split(",")))
    before = set(granted)
    users = x("res.users", "search", [["login", "=", LOGIN]], context={"active_test": False})
    if not users:
        return
    for xmlid in GROUPS:
        if xmlid in granted or "." not in xmlid:
            continue
        mod, name = xmlid.split(".", 1)
        rec = x("ir.model.data", "search_read", [["module", "=", mod], ["name", "=", name], ["model", "=", "res.groups"]],
                fields=["res_id"], limit=1)
        if not rec:
            continue  # app not installed (yet)
        x("res.users", "write", users, {"group_ids": [(4, rec[0]["res_id"])]})
        granted.add(xmlid)
        log(f"granted {xmlid} to {LOGIN}")
    if granted != before:
        value = ",".join(sorted(granted))
        if param:
            x("ir.config_parameter", "write", [param[0]["id"]], {"value": value})
        else:
            x("ir.config_parameter", "create", {"key": PARAM, "value": value})


def once():
    if len(PASSWORD) < 16:
        sys.exit("mcp-setup: ODOO_PASSWORD must be at least 16 characters")
    log(f"waiting for Odoo at {URL} (database {DB})")
    wait_for_odoo()
    admin_uid = auth(ADMIN, ADMIN_PW)
    if not admin_uid:
        if auth(LOGIN, PASSWORD):
            log(f"admin login refused (password changed?); {LOGIN} works, so groups of new apps are not granted automatically")
            return
        sys.exit(f"mcp-setup: neither {ADMIN} nor {LOGIN} can log in; set ODOO_ADMIN_PASSWORD to the current admin password")
    m = models()
    x = lambda model, method, *a, **kw: m.execute_kw(DB, admin_uid, ADMIN_PW, model, method, list(a), kw)
    users = x("res.users", "search_read", [["login", "=", LOGIN]], fields=["id", "active"],
              context={"active_test": False})
    if not users:
        base = x("ir.model.data", "search_read", [["module", "=", "base"], ["name", "=", "group_user"]],
                 fields=["res_id"], limit=1)[0]["res_id"]
        x("res.users", "create", {"name": NAME, "login": LOGIN, "password": PASSWORD, "group_ids": [(6, 0, [base])]})
        log(f"created Odoo user {LOGIN} ({NAME}), internal user without admin rights")
    elif not auth(LOGIN, PASSWORD):
        x("res.users", "write", [users[0]["id"]], {"password": PASSWORD, "active": True})
        log(f"reset the password of {LOGIN} to ODOO_PASSWORD")
    grant_groups(admin_uid)
    if not auth(LOGIN, PASSWORD):
        sys.exit(f"mcp-setup: {LOGIN} still cannot log in")
    log(f"{LOGIN} ready; starting the MCP server")


def loop():
    while True:
        time.sleep(300)
        try:
            uid = auth(ADMIN, ADMIN_PW)
            if uid:
                grant_groups(uid)
        except Exception as e:  # noqa: BLE001
            log(f"group sync failed: {e}")


if __name__ == "__main__":
    once() if sys.argv[1:] == ["once"] else loop()
 | Setup script: waits for Odoo, creates the MCP user, grants MCP_USER_GROUPS (do not change) |
| `MCP_USER_NAME` | Odoo MCP | AI Agent (MCP) | Display name of the MCP user in Odoo (shows on records it creates) |
| `ODOO_MCP_HOST` | Odoo MCP | 0.0.0.0 | Listen address on the private network |
| `ODOO_MCP_PORT` | Odoo MCP | - | Same as PORT |
| `ODOO_PASSWORD` | Odoo MCP | (secret) | Password of that user (generated). The setup sets it again if it stops working; change it here to rotate |
| `MCP_USER_GROUPS` | Odoo MCP | base.group_user,base.group_partner_manager,sales_team.group_sale_salesman_all_leads,account.group_account_invoice,stock.group_stock_user,purchase.group_purchase_user,project.group_project_user,mrp.group_mrp_user | Odoo groups granted to the MCP user, once each, as soon as their app is installed (checked every 5 minutes). A group you remove in Odoo stays removed. Default: user-level Sales, Invoicing, Inventory, Purchase, Project, Manufacturing and contact creation; no admin rights |
| `ODOO_ADMIN_LOGIN` | Odoo MCP | (secret) | Odoo administrator login, used only to create the MCP user and grant its groups (auto-configured) |
| `ODOO_MCP_MAX_LIMIT` | Odoo MCP | 100 | Most records one search may return |
| `ODOO_MCP_TRANSPORT` | Odoo MCP | streamable-http | Serve MCP over streamable HTTP (do not change) |
| `ODOO_ADMIN_PASSWORD` | Odoo MCP | (secret) | Odoo administrator password, used only by the setup step (auto-configured). If you change the admin password in Odoo, set it here too or new apps are not granted to the MCP user |
| `ODOO_MCP_DEFAULT_LIMIT` | Odoo MCP | 25 | Records returned per search when the client asks for no limit |
| `ODOO_MCP_SESSION_IDLE_TIMEOUT` | Odoo MCP | 3600 | Seconds before an idle MCP session expires |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'if [ ${#PROXY_TOKEN} -lt 32 ]; then echo "Token Proxy: PROXY_TOKEN must be at least 32 characters" >&2; exit 1; fi; case "$PROXY_TOKEN" in *[!A-Za-z0-9]*) echo "Token Proxy: PROXY_TOKEN must contain letters and digits only" >&2; exit 1;; esac; if [ -z "$UPSTREAM_URL" ]; then echo "Token Proxy: UPSTREAM_URL is empty" >&2; exit 1; fi; printf "%s\n" "$CADDYFILE" > /etc/caddy/Caddyfile && echo "Token Proxy: forwarding to $UPSTREAM_URL" && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/bash -c 'printenv ODOO_RUN_SH > /tmp/odoo-run.sh; rm -rf /var/lib/odoo/lost+found; [ "$(stat -c %U /var/lib/odoo)" = odoo ] || chown -R odoo:odoo /var/lib/odoo; exec runuser -u odoo -- bash /tmp/odoo-run.sh'`
- **Healthcheck:** `/web/health`
- **Volume:** `/var/lib/odoo`
- **Start command:** `/bin/sh -c 'printenv MCP_SETUP_PY > /tmp/mcp-setup.py && python /tmp/mcp-setup.py once && { python /tmp/mcp-setup.py loop & } && exec mcp-server-odoo'`
- **Healthcheck:** `/health`

**Category:** Other

[View on Railway →](https://railway.com/deploy/odoo-20-mcp)
