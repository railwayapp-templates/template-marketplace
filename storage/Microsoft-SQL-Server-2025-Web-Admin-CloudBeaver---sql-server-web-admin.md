# Deploy Microsoft SQL Server 2025 + Web Admin (CloudBeaver) on Railway

MSSQL with a browser SQL editor, already connected. Private by default.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sql-server-web-admin)

## About

![Microsoft logo](https://github.com/microsoft.png)

This template gives you **Microsoft SQL Server 2025** and a web admin to run it from your browser. The web admin is **CloudBeaver Community**, the open source web version of DBeaver. It is already connected to your server, so you sign in and start writing SQL, with no desktop tool to install. The database stays on Railway's private network until you decide to open it. Versions are pinned: SQL Server 2025 CU11 (Express edition) and CloudBeaver 26.3.1. Expect roughly $12 to $25 a month on Railway for light use (approximate).

---

**SQL in the browser.** Browse tables, edit rows, run scripts, view diagrams and export results from any computer.

**No password hunting.** The connection to SQL Server is created for you on the first start, with the generated password saved.

**Private by default.** Only services in the same Railway project can reach port `1433`.

**Data on volumes.** Databases, users and saved scripts stay in place after a restart or redeploy.

**A full engine.** You get T-SQL, stored procedures, views, JSON, full transactions and the new vector type of SQL Server 2025.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SQL Server | `mcr.microsoft.com/mssql/server:2025-CU11-ubuntu-24.04` | Database |
| Web Admin | `dbeaver/cloudbeaver:26.3.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MSSQL_PID` | SQL Server | Express | Edition to run. Express is free for production within its limits. |
| `ACCEPT_EULA` | SQL Server | Y | Y means you accept Microsoft's license terms for SQL Server. It will not start without it. |
| `MSSQL_TCP_PORT` | SQL Server | 1433 | Port SQL Server listens on. |
| `MSSQL_COLLATION` | SQL Server | SQL_Latin1_General_CP1_CI_AS | Default sorting and language rules. Set it before the first start. |
| `MSSQL_SA_PASSWORD` | SQL Server | (secret) | Password of the sa admin login. Generated for you and used on first start. |
| `MSSQL_AGENT_ENABLED` | SQL Server | false | SQL Server Agent runs scheduled jobs. Express does not include it, so keep false. |
| `MSSQL_MEMORY_LIMIT_MB` | SQL Server | 2048 | The most memory SQL Server may use, in MB. |
| `PORT` | Web Admin | 8978 | Port of the web admin. Railway's health check uses it too. |
| `JAVA_OPTS` | Web Admin | -Xmx768m | Memory limit for the web admin. |
| `CB_ADMIN_NAME` | Web Admin | cbadmin | User name for your first sign-in. |
| `CB_SERVER_URL` | Web Admin | - | Public address of the web admin. Change it if you add a custom domain. |
| `CB_SERVER_NAME` | Web Admin | SQL Server Admin | Name shown in the web admin. |
| `CB_ADMIN_PASSWORD` | Web Admin | (secret) | Password for your first sign-in. Generated for you. |
| `STARTER_CONNECTION` | Web Admin | - | The SQL Server connection created on first start. Leave as is. |
| `CLOUDBEAVER_WEB_SERVER_PORT` | Web Admin | - | Port CloudBeaver listens on. Follows PORT. |
| `CLOUDBEAVER_APP_ANONYMOUS_ACCESS_ENABLED` | Web Admin | false | false means visitors must sign in. |
| `CLOUDBEAVER_APP_SUPPORTS_CUSTOM_CONNECTIONS` | Web Admin | false | false means only admins can add database connections. |

## Configuration

- **Start command:** `/opt/mssql/bin/sqlservr -T1800`
- **Volume:** `/var/opt/mssql`
- **Start command:** `/bin/sh -c "printenv STARTER_CONNECTION > conf/initial-data-sources.conf && exec ./launch-product.sh"`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/cloudbeaver/workspace`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/sql-server-web-admin)
