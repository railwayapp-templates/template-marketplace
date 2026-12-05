# Deploy OpenStatus on Railway

Uptime monitoring and public status pages, with checks run from Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/status-page)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/status-page?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=openstatus)

[OpenStatus](https://github.com/openstatusHQ/openstatus) is an open-source uptime monitor and status page. You add HTTP, TCP, DNS or ping monitors in its dashboard; it checks them on a schedule, charts response times and uptime, alerts you on Slack, Discord, Telegram, PagerDuty, webhooks and more when something breaks, and publishes a status page your users can open to see what is up, past incidents and planned maintenance. It is licensed AGPL-3.0. This template runs the whole self-hosted stack on Railway: the dashboard, the public status page, the background workflows, a checker that runs your monitors from Railway, libSQL for the data and Tinybird Local for the check results.

This is a community template, not made or supported by OpenStatus.

Deploy and wait for every service to turn green. The first boot takes a few minutes: Tinybird Local starts, and the Probe service loads OpenStatus's analytics tables into it before checks begin.

**Signing in:** open the Dashboard's Railway domain, enter your email and press "Sign in". No email is sent: the sign-in link is printed in the **Dashboard** service's deploy logs (the line starting with `>>> Magic Link:`). Open it and you are in. Only people who can read your Railway logs can sign in this way, so a stranger who finds the address cannot. To let teammates in, invite them from the dashboard and send them the link from the logs, or set up GitHub or Google sign-in (see below).

**Your first status page:** create a status page in the dashboard, add your monitors to it and publish it. The first status page you create answers on the **Status** service's Railway domain; the Probe service sets that up within 30 seconds. For more pages, or your own domain, add a custom domain to the Status service in Railway and list the pages in `STATUS_PAGE_DOMAINS` on the Probe service, for example `acme=status.acme.com,beta=beta-status.acme.com` (page slug = host name).

**Where checks run from:** every new monitor is linked to a private location called "Railway" and checked by the Probe service, from the Railway region the template is deployed in. OpenStatus Cloud's worldwide checker regions are not part of the open-source release, so the region list on a monitor has no effect here. To check from more places, run upstream's private-location container anywhere else and point it at this deploy (see upstream's docs). To stop a monitor being linked automatically, unlink it in the dashboard (that sticks) or set `AUTO_LINK_MONITORS=false` on the Probe service.

**Alerts:** Slack, Discord, Telegram, webhooks, PagerDuty, Opsgenie, ntfy and the other chat and webhook channels work. Email alerts and email sign-in do not: upstream sends them through Resend from its own domain, which a self-hosted install cannot use.

**Plan limits:** a self-hosted install has no billing, so the Probe service puts every workspace on the full limits of upstream's top plan (100 monitors, 30-second checks, 20 status pages and so on).

**GitHub or Google sign-in (optional):** create an OAuth app with the callback `https://‹dashboard domain›/api/auth/callback/github` (or `/google`) and fill `AUTH_GITHUB_ID` and `AUTH_GITHUB_SECRET` (or the Google pair) on the Dashboard service. Note that this lets anyone with a GitHub or Google account create a workspace on your install.

**Your data:** monitors, pages and accounts are in the libSQL service, check results in the Tinybird service, each on its own volume. Redeploys keep both.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Probe | `ghcr.io/two-workspaces/openstatus:3105cf7` | Worker |
| libSQL | `ghcr.io/tursodatabase/libsql-server:v0.24.33` | Database |
| Tinybird | `tinybirdco/tinybird-local@sha256:8ca42307d1bff63ba0a2bd96c0d03856f1c58c74118c8fcc825091cf22032e78` | Database |
| Workflows | `ghcr.io/openstatushq/openstatus-workflows:50fe8c5` | Worker |
| Status | `ghcr.io/openstatushq/openstatus-status-page:50fe8c5` | Web service |
| Dashboard | `ghcr.io/openstatushq/openstatus-dashboard:50fe8c5` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CRON_SECRET` | Probe | (secret) | Same secret as the Workflows service. |
| `DATABASE_URL` | Probe | - | libSQL over the private network; leave as is. |
| `TINYBIRD_URL` | Probe | - | Tinybird Local over the private network; leave as is. |
| `WORKFLOWS_URL` | Probe | - | Where check results and the health cron go; leave as is. |
| `TINYBIRD_TOKEN` | Probe | (secret) | Tinybird Local's workspace token; leave as is. |
| `AUTO_LINK_MONITORS` | Probe | true | Checks each new monitor from this location. Set false to pick locations yourself in the dashboard. |
| `STATUS_PAGE_DOMAIN` | Probe | - | The first status page you create is served on this address. |
| `DATABASE_AUTH_TOKEN` | Probe | (secret) | libSQL has no auth token here. |
| `STATUS_PAGE_DOMAINS` | Probe | - | Optional: more pages on your own domains, as slug=host pairs separated by commas (status=status.example.com). Add each domain to the Status service in Railway too. |
| `PRIVATE_LOCATION_NAME` | Probe | Railway | Name of the check location this service runs in every workspace. |
| `PORT` | libSQL | 8080 | Port for the healthcheck. |
| `SQLD_NODE` | libSQL | primary | Single primary node. |
| `SQLD_HTTP_LISTEN_ADDR` | libSQL | [::]:8080 | Listens on the private network (IPv4 and IPv6). |
| `PORT` | Tinybird | 7181 | Tinybird's API port. |
| `TB_LOCAL_MCP` | Tinybird | false | Tinybird's MCP server is off (saves ~200 MB). |
| `TB_LOCAL_KAFKA` | Tinybird | false | Kafka ingestion is off (saves ~160 MB). |
| `TB_LOCAL_USER_TOKEN` | Tinybird | (secret) | User token of the same Tinybird Local install. |
| `OPENBLAS_NUM_THREADS` | Tinybird | 1 | Without this, Tinybird's setup crashes on hosts with many CPUs. |
| `TB_LOCAL_CSV_WORKERS` | Tinybird | 1 | One CSV worker (OpenStatus ingests events, not CSV). |
| `TB_LOCAL_WORKSPACE_TOKEN` | Tinybird | (secret) | Workspace token every service uses. Tinybird has no public domain: like Tinybird Local itself, it is open to the project's private network only. |
| `PORT` | Workflows | 3000 | Port on the private network. |
| `SITE_URL` | Workflows | - | Base address used in links. |
| `SELF_HOST` | Workflows | true | Self-hosted mode: sign-in by magic link printed in the Dashboard deploy logs. Leave it. |
| `CRON_SECRET` | Workflows | (secret) | Shared by the Probe service to call the workflow crons. Generated. |
| `DATABASE_URL` | Workflows | - | libSQL over the private network; leave as is. |
| `TINYBIRD_URL` | Workflows | - | Tinybird Local over the private network; leave as is. |
| `DASHBOARD_URL` | Workflows | - | Dashboard address used in alert messages. |
| `RESEND_API_KEY` | Workflows | (secret) | Upstream sends mail from its own domain, so a Resend key of yours can't send; with this placeholder the magic link goes to the Dashboard deploy logs. |
| `TINY_BIRD_API_KEY` | Workflows | (secret) | Tinybird Local's workspace token; leave as is. |
| `DATABASE_AUTH_TOKEN` | Workflows | (secret) | libSQL has no auth token here: it has no public domain. |
| `PORT` | Status | 3000 | Port the Railway domain points at. |
| `HOSTNAME` | Status | :: | Listens on IPv4 and IPv6. |
| `SELF_HOST` | Status | true | Self-hosted mode: sign-in by magic link printed in the Dashboard deploy logs. Leave it. |
| `AUTH_SECRET` | Status | (secret) | Signs viewer sessions on protected pages. Generated. |
| `CRON_SECRET` | Status | (secret) | Same secret as the Workflows service. |
| `DATABASE_URL` | Status | - | libSQL over the private network; leave as is. |
| `TINYBIRD_URL` | Status | - | Tinybird Local over the private network; leave as is. |
| `RESEND_API_KEY` | Status | (secret) | Upstream sends mail from its own domain, so a Resend key of yours can't send; with this placeholder the magic link goes to the Dashboard deploy logs. |
| `AUTH_TRUST_HOST` | Status | true | Trusts Railway's proxy. |
| `NEXT_PUBLIC_URL` | Status | - | This status page's address. |
| `TINY_BIRD_API_KEY` | Status | (secret) | Tinybird Local's workspace token; leave as is. |
| `DATABASE_AUTH_TOKEN` | Status | (secret) | libSQL has no auth token here: it has no public domain. |
| `PORT` | Dashboard | 3000 | Port the Railway domain points at. |
| `AUTH_URL` | Dashboard | - | This dashboard's address, for sign-in links. Change it if you add your own domain. |
| `HOSTNAME` | Dashboard | :: | Listens on IPv4 and IPv6. |
| `SELF_HOST` | Dashboard | true | Self-hosted mode: sign-in by magic link printed in the Dashboard deploy logs. Leave it. |
| `AUTH_SECRET` | Dashboard | (secret) | Signs sessions. Generated. |
| `CRON_SECRET` | Dashboard | (secret) | Same secret as the Workflows service. |
| `AUTH_OIDC_ID` | Dashboard | - | Optional, with AUTH_OIDC_ISSUER. |
| `DATABASE_URL` | Dashboard | - | libSQL over the private network; leave as is. |
| `TINYBIRD_URL` | Dashboard | - | Tinybird Local over the private network; leave as is. |
| `AUTH_GITHUB_ID` | Dashboard | - | Optional GitHub sign-in. Anyone with a GitHub account could then sign up, so leave empty unless you want that. |
| `RESEND_API_KEY` | Dashboard | (secret) | Upstream sends mail from its own domain, so a Resend key of yours can't send; with this placeholder the magic link goes to the Dashboard deploy logs. |
| `AUTH_TRUST_HOST` | Dashboard | true | Trusts Railway's proxy for the sign-in callback address. |
| `NEXT_PUBLIC_URL` | Dashboard | - | This dashboard's address. |
| `AUTH_OIDC_ISSUER` | Dashboard | - | Optional single sign-on with your own OIDC provider (Keycloak, Authentik, Entra ID...). |
| `AUTH_OIDC_SECRET` | Dashboard | (secret) | Optional, with AUTH_OIDC_ISSUER. |
| `TINY_BIRD_API_KEY` | Dashboard | (secret) | Tinybird Local's workspace token; leave as is. |
| `AUTH_GITHUB_SECRET` | Dashboard | (secret) | Optional, with AUTH_GITHUB_ID. |
| `DATABASE_AUTH_TOKEN` | Dashboard | (secret) | libSQL has no auth token here: it has no public domain. |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/var/lib/sqld`
- **Start command:** `/bin/bash -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); if [ "$m" != max ] && [ "${m:-0}" -lt 1900000000 ] 2>/dev/null; then echo "Tinybird Local needs 2 GB of memory and this plan gives each service $((m/1048576)) MB, so it is not started (it would only crash-loop). Move to a plan with 2 GB per service and redeploy."; exec sleep infinity; fi; mkdir -p /data/clickhouse /data/redis /data/object-storage; for p in /var/lib/clickhouse:/data/clickhouse /redis-data:/data/redis /var/lib/object-storage:/data/object-storage; do if [ ! -L "${p%%:*}" ]; then rm -rf "${p%%:*}"; ln -s "${p##*:}" "${p%%:*}"; fi; done; mkdir -p /etc/clickhouse-server/config.d; printf %s "<clickhouse><max_thread_pool_size>300</max_thread_pool_size><max_thread_pool_free_size>32</max_thread_pool_free_size><concurrent_threads_soft_limit_num>16</concurrent_threads_soft_limit_num><background_schedule_pool_size>32</background_schedule_pool_size><background_common_pool_size>4</background_common_pool_size><background_buffer_flush_schedule_pool_size>4</background_buffer_flush_schedule_pool_size><background_distributed_schedule_pool_size>4</background_distributed_schedule_pool_size><background_message_broker_schedule_pool_size>4</background_message_broker_schedule_pool_size><background_move_pool_size>2</background_move_pool_size><background_fetches_pool_size>2</background_fetches_pool_size><max_io_thread_pool_size>16</max_io_thread_pool_size><max_active_parts_loading_thread_pool_size>8</max_active_parts_loading_thread_pool_size><max_outdated_parts_loading_thread_pool_size>8</max_outdated_parts_loading_thread_pool_size><max_parts_cleaning_thread_pool_size>8</max_parts_cleaning_thread_pool_size><tables_loader_foreground_pool_size>8</tables_loader_foreground_pool_size><tables_loader_background_pool_size>8</tables_loader_background_pool_size></clickhouse>" > /etc/clickhouse-server/config.d/railway-threads.xml; grep -q "listen \[::\]:7181" /etc/nginx/sites-enabled/tinybird.conf || sed -i "s/listen 7181 default_server;/listen 7181 default_server; listen [::]:7181 default_server;/" /etc/nginx/sites-enabled/tinybird.conf; (sleep 3; exec tail -n 0 -F /var/log/tinybird-local-setup.log) & exec /usr/bin/supervisord'`
- **Volume:** `/data`
- **Healthcheck:** `/ping`
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); if [ "$m" != max ] && [ "${m:-0}" -lt 1900000000 ] 2>/dev/null; then M=$m exec node -e "eval(atob(\"Y29uc3QgaD1yZXF1aXJlKCdodHRwJyk7Y29uc3QgYj0nPCFkb2N0eXBlIGh0bWw+PG1ldGEgY2hhcnNldD11dGYtOD48bWV0YSBuYW1lPXZpZXdwb3J0IGNvbnRlbnQ9IndpZHRoPWRldmljZS13aWR0aCI+PHRpdGxlPk9wZW5TdGF0dXMgbmVlZHMgbW9yZSBtZW1vcnk8L3RpdGxlPjxib2R5IHN0eWxlPSJmb250OjE2cHgvMS41IHN5c3RlbS11aTttYXgtd2lkdGg6MzZlbTttYXJnaW46NGVtIGF1dG87cGFkZGluZzowIDFlbSI+PGgxPk9wZW5TdGF0dXMgbmVlZHMgMiBHQiBwZXIgc2VydmljZTwvaDE+PHA+SXRzIFRpbnliaXJkIHNlcnZpY2UgKHRoZSB0aW1lLXNlcmllcyBzdG9yZSBiZWhpbmQgZXZlcnkgY2hhcnQgYW5kIHVwdGltZSBiYXIpIG5lZWRzIDIgR0Igb2YgbWVtb3J5LCBhbmQgdGhpcyBwbGFuIGdpdmVzIGVhY2ggc2VydmljZSAnK01hdGgucm91bmQoK3Byb2Nlc3MuZW52Lk0vMTA0ODU3NikrJyBNQi48L3A+PHA+TW92ZSB0aGUgcHJvamVjdCB0byBhIHBsYW4gdGhhdCBhbGxvd3MgMiBHQiBwZXIgc2VydmljZSAoSG9iYnkgb3IgYWJvdmUpLCB0aGVuIHJlZGVwbG95IHRoZSBUaW55YmlyZCwgRGFzaGJvYXJkIGFuZCBTdGF0dXMgc2VydmljZXMuIE5vdGhpbmcgaGFzIGJlZW4gc2V0IHVwIHlldCwgc28gbm90aGluZyBpcyBsb3N0LjwvcD4nO2guY3JlYXRlU2VydmVyKChxLHMpPT57cy53cml0ZUhlYWQocS51cmwuc3RhcnRzV2l0aCgnL2FwaS9oZWFsdGgnKT8yMDA6NTAzLHsnY29udGVudC10eXBlJzondGV4dC9odG1sOyBjaGFyc2V0PXV0Zi04J30pO3MuZW5kKGIpfSkubGlzdGVuKCtwcm9jZXNzLmVudi5QT1JUfHwzMDAwLCc6OicpO2NvbnNvbGUubG9nKCdNZW1vcnkgY2FwICcrTWF0aC5yb3VuZCgrcHJvY2Vzcy5lbnYuTS8xMDQ4NTc2KSsnIE1CIGlzIGJlbG93IHRoZSAyIEdCIFRpbnliaXJkIG5lZWRzOiBzZXJ2aW5nIGEgbm90aWNlIHBhZ2UgaW5zdGVhZCBvZiBPcGVuU3RhdHVzLicp\"))"; fi; exec docker-entrypoint.sh node server.js'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability

[View on Railway →](https://railway.com/deploy/status-page)
