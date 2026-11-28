# Deploy Plausible on Railway

Cookieless Google Analytics alternative on ClickHouse + Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plausible-1)

## About

Plausible Analytics is lightweight, open-source web analytics, an alternative to Google Analytics. It needs no cookies and collects no personal data, so most sites can use it without a cookie banner. The tracking script is under 1 KB, and the dashboard shows visitors, pages, sources, countries, devices, goals and funnels on a single page.

Plausible Community Edition runs as one Elixir app with two databases: PostgreSQL for users, sites and settings, and ClickHouse for pageviews and events. ClickHouse uses a lot of memory and disk with its default settings, both databases have to be created and migrated on the first start and after upgrades, and a fresh install lets the first visitor to the sign-up page become the owner, so the owner account should exist before the URL is shared.

This template creates your owner account at deploy and limits sign-up to people you invite. Postgres and ClickHouse are private, on volumes, and ClickHouse runs with Plausible's low-memory settings and small internal log tables. Databases are created and migrated on every start, and every version is pinned and tested.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| ClickHouse | `clickhouse/clickhouse-server:24.12.6.70-alpine` | Database |
| Plausible | `ghcr.io/plausible/community-edition:v3.2.2` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | plausible_db | Database name (sites, users, settings) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `CLICKHOUSE_DB` | ClickHouse | plausible_events_db | Database for events |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user |
| `CLICKHOUSE_RUN_SH` | ClickHouse | # ClickHouse for Plausible on Railway: keeps internal log tables small and
# uses Plausible's low-memory settings, then starts the official entrypoint.
# The image already listens on IPv6 and IPv4, which Railway's private network needs.
set -eu
cat > /etc/clickhouse-server/config.d/railway.xml <<'XML'
<clickhouse>
    <logger><level>warning</level><console>true</console></logger>
    <mark_cache_size>524288000</mark_cache_size>
    <trace_log remove="remove"/>
    <text_log remove="remove"/>
    <metric_log remove="remove"/>
    <asynchronous_metric_log remove="remove"/>
    <processors_profile_log remove="remove"/>
    <query_metric_log remove="remove"/>
    <query_thread_log remove="remove"/>
    <query_views_log remove="remove"/>
    <asynchronous_insert_log remove="remove"/>
    <opentelemetry_span_log remove="remove"/>
    <session_log remove="remove"/>
    <query_log replace="1">
        <database>system</database>
        <table>query_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <engine>ENGINE = MergeTree PARTITION BY event_date ORDER BY (event_time) TTL event_date + interval 7 day SETTINGS ttl_only_drop_parts=1</engine>
    </query_log>
    <part_log><ttl>event_date + INTERVAL 7 DAY DELETE</ttl></part_log>
    <error_log><ttl>event_date + INTERVAL 7 DAY DELETE</ttl></error_log>
</clickhouse>
XML
cat > /etc/clickhouse-server/users.d/railway-low-resources.xml <<'XML'
<clickhouse>
    <profiles>
        <default>
            <max_threads>1</max_threads>
            <max_block_size>8192</max_block_size>
            <max_download_threads>1</max_download_threads>
            <input_format_parallel_parsing>0</input_format_parallel_parsing>
            <output_format_parallel_formatting>0</output_format_parallel_formatting>
        </default>
    </profiles>
</clickhouse>
XML
exec /entrypoint.sh
 | Start script: small log tables and low-memory settings, then the official entrypoint |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 1 | Lets the user manage access (needed by Plausible migrations) |
| `PORT` | Plausible | 8000 | Port Railway routes the public domain to |
| `TMPDIR` | Plausible | /var/lib/plausible/tmp | Temporary files on the volume |
| `CH_HOST` | Plausible | - | ClickHouse host the start script waits for |
| `PG_HOST` | Plausible | - | Postgres host the start script waits for |
| `BASE_URL` | Plausible | - | Public URL of Plausible. Change it when you add a custom domain |
| `ECTO_IPV6` | Plausible | true | Connect to Postgres over Railway's IPv6 private network |
| `HTTP_PORT` | Plausible | 8000 | Port Plausible listens on |
| `ADMIN_NAME` | Plausible | Admin | Display name of the owner account |
| `ADMIN_EMAIL` | Plausible | - | Email of the owner account, created on first start. You log in with it |
| `DATABASE_URL` | Plausible | - | Postgres connection (private network) |
| `ECTO_CH_IPV6` | Plausible | true | Connect to ClickHouse over Railway's IPv6 private network |
| `ADMIN_PASSWORD` | Plausible | (secret) | Owner password (generated). Read it here after deploy |
| `TOTP_VAULT_KEY` | Plausible | - | Encryption key for two-factor secrets (generated, 32 bytes base64) |
| `SECRET_KEY_BASE` | Plausible | (secret) | Session signing key (generated) |
| `PLAUSIBLE_RUN_SH` | Plausible | # Plausible CE on Railway. Waits for Postgres and ClickHouse, creates and
# migrates both databases, creates the owner account from ADMIN_EMAIL and
# ADMIN_PASSWORD on the first start (so the first visitor can't claim it),
# then starts Plausible.
set -eu
log() { echo "plausible-setup: $*"; }
# Railway mounts the volume as root. Start as root (RAILWAY_RUN_UID=0) only to
# give the volume to the plausible user, then run this script again as that user.
if [ "$(id -u)" = "0" ]; then
  mkdir -p /var/lib/plausible/tmp
  chown -R plausible /var/lib/plausible
  exec su -p plausible -s /bin/sh -c "sh /tmp/run.sh"
fi
mkdir -p /var/lib/plausible/tmp

wait_for() {
  i=0
  until nc -z "$1" "$2" 2>/dev/null; do
    i=$((i + 1))
    if [ "$i" -gt 150 ]; then log "$3 is not reachable after 5 minutes"; exit 1; fi
    sleep 2
  done
}
log "waiting for Postgres and ClickHouse"
wait_for "$PG_HOST" 5432 Postgres
wait_for "$CH_HOST" 8123 ClickHouse

log "creating and migrating the databases"
/entrypoint.sh db createdb
/entrypoint.sh db migrate

cat > /tmp/plausible-admin.exs <<'EXS'
:ok = Application.ensure_loaded(:plausible)
Enum.each([:ssl, :postgrex, :ch, :ecto], &Application.ensure_all_started/1)
{:ok, _} = Plausible.Repo.start_link(pool_size: 2)
alias Plausible.{Repo, Auth}
email = System.get_env("ADMIN_EMAIL", "") |> String.trim() |> String.downcase()
password = System.get_env("ADMIN_PASSWORD", "")
name = System.get_env("ADMIN_NAME", "Admin")
cond do
  Repo.exists?(Auth.User) ->
    IO.puts("plausible-setup: an account exists, leaving accounts unchanged")
  email == "" or password == "" ->
    IO.puts("plausible-setup: ADMIN_EMAIL and ADMIN_PASSWORD must be set to create the owner account")
    System.halt(1)
  true ->
    changeset = Auth.User.new(%{"name" => name, "email" => email, "password" => password, "password_confirmation" => password})
    {:ok, user} = Repo.insert(changeset)
    user = user |> Ecto.Changeset.change(email_verified: true) |> Repo.update!()
    {:ok, _team} = Plausible.Teams.get_or_create(user)
    IO.puts("plausible-setup: created owner account #{email}")
end
EXS
/app/bin/plausible eval "$(cat /tmp/plausible-admin.exs)"

log "starting Plausible"
exec /entrypoint.sh run
 | Start script: waits for the databases, migrates, creates the owner account, starts Plausible |
| `DISABLE_REGISTRATION` | Plausible | invite_only | Who can sign up: invite_only (team invitations only), true (nobody) or false (anyone) |
| `CLICKHOUSE_DATABASE_URL` | Plausible | - | ClickHouse connection (private network) |
| `ENABLE_EMAIL_VERIFICATION` | Plausible | false | Require email verification for new accounts (needs email settings) |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Plausible | true | Private-network DNS fix for Alpine images |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv CLICKHOUSE_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/sh -c "printenv PLAUSIBLE_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api/system/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/plausible`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/plausible-1)
