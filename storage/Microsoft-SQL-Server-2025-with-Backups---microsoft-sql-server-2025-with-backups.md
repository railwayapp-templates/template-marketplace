# Deploy Microsoft SQL Server 2025 with Backups on Railway

SQL Server 2025, Express edition by default, with daily Bucket backups.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/microsoft-sql-server-2025-with-backups)

## About

Microsoft SQL Server is the relational database behind countless .NET, Java and enterprise applications. This community template runs SQL Server 2025 on Linux from Microsoft's official container image, with the free Express edition by default, an app database and login created for you, TCP access for SSMS and other tools, and daily backups to a Railway Bucket.

SQL Server in a container needs a few things done right: the licence terms must be accepted, the edition must fit how you use it, the volume must belong to the `mssql` user, and the transaction log must be written in a way the storage supports. On Railway's volumes SQL Server 2025 crashed during its first start until trace flag 1800 (4 KB-aligned log writes) was set; this template sets it. It also creates `MSSQL_DATABASE` with a least-privilege login, keeps that login's password in sync with the variable, exposes a private healthcheck, and backs up every user database with SQL Server's own `BACKUP DATABASE ... WITH CHECKSUM`, verified and compressed, to a Bucket.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SQL Server Backup | [baranberkay96/mssql-server-railway](https://github.com/baranberkay96/mssql-server-railway) (branch: main) (root: /services/backup) | Worker |
| SQL Server | [baranberkay96/mssql-server-railway](https://github.com/baranberkay96/mssql-server-railway) (branch: main) (root: /services/mssql) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MSSQL_HOST` | SQL Server Backup | - | SQL Server private hostname. |
| `RESTORE_RUN` | SQL Server Backup | latest | Restore only (start command /usr/local/bin/mssql-backup restore): run folder to restore, or latest. |
| `BACKUP_PREFIX` | SQL Server Backup | mssql | Folder in the bucket; each run writes {prefix}/{UTC timestamp}/. |
| `MSSQL_DATABASE` | SQL Server Backup | - | Default database for restores. |
| `RESTORE_TARGET` | SQL Server Backup | - | Restore only: name of the restored database. Empty = {database}_restored. |
| `BACKUP_KEEP_MIN` | SQL Server Backup | 3 | Always keep at least this many complete runs, whatever their age. |
| `BACKUP_DATABASES` | SQL Server Backup | - | Databases to back up, comma-separated. Empty = every online user database. |
| `BACKUP_S3_BUCKET` | SQL Server Backup | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | SQL Server Backup | - | Bucket region. |
| `RESTORE_DATABASE` | SQL Server Backup | - | Restore only: database to restore from that run. Empty = MSSQL_DATABASE. |
| `BACKUP_ZSTD_LEVEL` | SQL Server Backup | 3 | zstd level 1 (fast) to 19 (small). Express cannot compress backups itself. |
| `MSSQL_HELPER_PORT` | SQL Server Backup | - | Port of the helper in the SQL Server container. |
| `RESTORE_OVERWRITE` | SQL Server Backup | false | Restore only: true allows replacing an existing database of that name. |
| `BACKUP_S3_ENDPOINT` | SQL Server Backup | - | Bucket S3 endpoint. |
| `MSSQL_BACKUP_TOKEN` | SQL Server Backup | (secret) | Token for the helper's backup endpoint (kept in sync by reference). |
| `BACKUP_WAIT_SECONDS` | SQL Server Backup | 600 | How long a run waits for SQL Server before failing. |
| `BACKUP_RETENTION_DAYS` | SQL Server Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_S3_ACCESS_KEY_ID` | SQL Server Backup | - | Bucket access key. |
| `BACKUP_S3_FORCE_PATH_STYLE` | SQL Server Backup | false | Keep false: Railway Buckets use virtual-hosted-style URLs. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | SQL Server Backup | (secret) | Bucket secret key. |
| `PORT` | SQL Server | 8080 | Port of the healthcheck and backup helper (private network only; SQL Server itself listens on 1433). |
| `MSSQL_PID` | SQL Server | Express | Edition: Express (free, licensed for production, 50 GB per database), EnterpriseDeveloper or StandardDeveloper (free, dev/test only), Evaluation (180 days), Standard/EnterpriseCore or a product key (your own licence). |
| `MSSQL_URL` | SQL Server | - | Private connection URL (go-mssqldb, node mssql, SQLAlchemy-style URL drivers) as the app login. |
| `MSSQL_HOST` | SQL Server | - | Private hostname of this server for other services. |
| `MSSQL_PORT` | SQL Server | 1433 | SQL Server port on the private network. |
| `ACCEPT_EULA` | SQL Server | - | Required: type Y to accept the Microsoft SQL Server licence terms (https://go.microsoft.com/fwlink/?LinkId=746388). Any other value keeps SQL Server stopped. |
| `MSSQL_APP_USER` | SQL Server | (secret) | Login created at boot with db_owner on MSSQL_DATABASE only; use it in apps instead of sa. |
| `MSSQL_DATABASE` | SQL Server | railway | Database created at boot if missing (letters, digits, _). Empty = none. |
| `MSSQL_JDBC_URL` | SQL Server | - | JDBC URL over the private network. |
| `MSSQL_COLLATION` | SQL Server | - | Server collation on the first boot (e.g. Latin1_General_100_CI_AS_SC_UTF8). Empty = SQL_Latin1_General_CP1_CI_AS. |
| `MSSQL_PUBLIC_URL` | SQL Server | - | Connection URL from outside Railway through the TCP proxy (egress is billed). |
| `MSSQL_SA_PASSWORD` | SQL Server | (secret) | Password of the sa administrator, generated at deploy. Applied on the first boot only; change it later with ALTER LOGIN sa, then update this variable. |
| `MSSQL_TRACE_FLAGS` | SQL Server | 1800 | Startup trace flags, comma-separated. 1800 = 4 KB-aligned log writes, needed on Railway volumes. Empty = none. |
| `MSSQL_APP_PASSWORD` | SQL Server | (secret) | Password of MSSQL_APP_USER, generated at deploy. Re-applied at every boot, so changing it here and redeploying changes the login. |
| `MSSQL_BACKUP_TOKEN` | SQL Server | (secret) | Bearer token for the private backup/restore endpoint on PORT, generated at deploy. The SQL Server Backup job references it. |
| `MSSQL_MEMORY_LIMIT_MB` | SQL Server | - | Memory SQL Server may use, in MB (minimum 2048). Empty = 80% of the service limit. Express uses at most 1,410 MB for its buffer pool anyway. |
| `MSSQL_CONNECTION_STRING` | SQL Server | - | ADO.NET / Microsoft.Data.SqlClient connection string over the private network. |
| `MSSQL_PUBLIC_CONNECTION_STRING` | SQL Server | - | ADO.NET connection string through the TCP proxy (SSMS, Azure Data Studio, VS Code). |

## Configuration

- **Healthcheck:** `/healthz`
- **TCP Proxies:** 1433
- **Volume:** `/var/opt/mssql`

**Category:** Storage · **Tags:** sql-server, mssql, microsoft, database, sql · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/microsoft-sql-server-2025-with-backups)
