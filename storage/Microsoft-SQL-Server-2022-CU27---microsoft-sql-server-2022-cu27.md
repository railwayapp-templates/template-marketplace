# Deploy Microsoft SQL Server 2022 CU27 on Railway

MSSQL Server 2022 Express, daily backups to a bucket, TCP proxy for SSMS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/microsoft-sql-server-2022-cu27)

## About

Microsoft SQL Server (MSSQL) is Microsoft's relational database for .NET, ASP.NET, Entity Framework and enterprise applications. This template runs SQL Server 2022 on Linux from Microsoft's official image, free Express edition by default, with a persistent volume, a public TCP endpoint for SSMS and daily backups to a Railway Bucket.

The template deploys the official `mcr.microsoft.com/mssql/server` image pinned to SQL Server 2022 CU27 GDR1, with your data on a Railway volume at `/var/opt/mssql`. The `sa` password is generated at deploy and meets SQL Server's password policy. A TCP proxy publishes port 1433, so you can connect from SQL Server Management Studio (SSMS), Azure Data Studio, DBeaver or `sqlcmd` on your machine, and other services in the project connect over the private network.

A second service, **Backup**, runs every day at 03:00 UTC. It uses SQL Server 2022's built-in `BACKUP DATABASE ... TO URL` with S3 storage to write a `.bak` file of every database straight into the included Railway Bucket. It keeps one file per database per weekday, so you always have the last 7 days. Restore with one `RESTORE DATABASE ... FROM URL` command.

SQL Server needs at least 2 GB of RAM, so it runs on the Hobby or Pro plan, not the free trial.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Backup | `mcr.microsoft.com/mssql/server:2022-CU27-GDR1-ubuntu-22.04` | Worker |
| MSSQL | `mcr.microsoft.com/mssql/server:2022-CU27-GDR1-ubuntu-22.04` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `S3_BUCKET` | Backup | - | Railway Bucket name |
| `MSSQL_HOST` | Backup | - | SQL Server to back up (private network) |
| `S3_ENDPOINT` | Backup | - | Railway Bucket endpoint |
| `BACKUP_PREFIX` | Backup | mssql-backups | Folder in the bucket for the .bak files |
| `BACKUP_RUN_SH` | Backup | #!/bin/sh
# Daily SQL Server backup to the Railway Bucket (runs on a cron schedule, then exits).
# Uses SQL Server 2022 BACKUP TO URL (S3), so the .bak files go straight from the server to the bucket.
# Rotation: one file per database per weekday (<db>_Mon.bak ... <db>_Sun.bak), overwritten a week later.
set -eu
SQLCMD=/opt/mssql-tools18/bin/sqlcmd
[ -x "$SQLCMD" ] || SQLCMD=/opt/mssql-tools/bin/sqlcmd
for v in MSSQL_HOST MSSQL_SA_PASSWORD S3_ENDPOINT S3_BUCKET S3_ACCESS_KEY_ID S3_SECRET_ACCESS_KEY; do
  eval "val=\${$v:-}"
  if [ -z "$val" ]; then echo "backup: $v is empty, nothing to do"; exit 1; fi
done
host="${S3_ENDPOINT#https://}"; host="${host#http://}"; host="${host%/}"
base="s3://$host/$S3_BUCKET"
prefix="${BACKUP_PREFIX:-mssql-backups}"; prefix="${prefix#/}"; prefix="${prefix%/}"
day="$(date -u +%a)"
esc() { printf '%s' "$1" | sed "s/'/''/g"; }
export SQLCMDPASSWORD="$MSSQL_SA_PASSWORD"
cat > /tmp/backup.sql <<SQL
SET NOCOUNT ON;
IF EXISTS (SELECT 1 FROM sys.credentials WHERE name = N'$(esc "$base")') DROP CREDENTIAL [$base];
CREATE CREDENTIAL [$base] WITH IDENTITY = 'S3 Access Key', SECRET = '$(esc "$S3_ACCESS_KEY_ID:$S3_SECRET_ACCESS_KEY")';
GO
SET NOCOUNT ON;
DECLARE @db sysname, @url nvarchar(1000), @sql nvarchar(max), @fail int = 0, @ok int = 0;
DECLARE @opt nvarchar(50) = CASE WHEN CAST(SERVERPROPERTY('EngineEdition') AS int) = 4 THEN N'' ELSE N', COMPRESSION' END;
DECLARE @list nvarchar(4000) = N'$(esc "${BACKUP_DATABASES:-}")';
DECLARE c CURSOR LOCAL FAST_FORWARD FOR
  SELECT name FROM sys.databases
  WHERE name <> N'tempdb' AND state_desc = N'ONLINE'
    AND (@list = N'' OR name IN (SELECT LTRIM(RTRIM(value)) FROM STRING_SPLIT(@list, N',')));
OPEN c; FETCH NEXT FROM c INTO @db;
WHILE @@FETCH_STATUS = 0
BEGIN
  SET @url = N'$(esc "$base/$prefix")/' + @db + N'/' + @db + N'_$day.bak';
  SET @sql = N'BACKUP DATABASE ' + QUOTENAME(@db) + N' TO URL = N''' + REPLACE(@url, N'''', N'''''') + N''' WITH FORMAT, INIT, CHECKSUM' + @opt;
  BEGIN TRY
    EXEC (@sql); SET @ok += 1; PRINT N'backup ok: ' + @url;
  END TRY
  BEGIN CATCH
    SET @fail += 1; PRINT N'backup FAILED: ' + @db + N': ' + ERROR_MESSAGE();
  END CATCH
  FETCH NEXT FROM c INTO @db;
END
CLOSE c; DEALLOCATE c;
PRINT CONCAT(N'backup: ', @ok, N' database(s) backed up, ', @fail, N' failed');
IF @fail > 0 RAISERROR (N'some backups failed', 16, 1);
SQL
echo "backup: connecting to $MSSQL_HOST, writing to $base/$prefix (weekday $day)"
exec "$SQLCMD" -S "tcp:$MSSQL_HOST,1433" -U sa -C -b -x -l 60 -t 0 -i /tmp/backup.sql
 | Backup script: backs up every online database (except tempdb) to the bucket with BACKUP TO URL, one file per database per weekday |
| `BACKUP_DATABASES` | Backup | - | Comma-separated database names to back up. Empty = all online databases except tempdb (including master, model and msdb) |
| `S3_ACCESS_KEY_ID` | Backup | - | Railway Bucket access key |
| `MSSQL_SA_PASSWORD` | Backup | (secret) | sa password of the MSSQL service |
| `S3_SECRET_ACCESS_KEY` | Backup | (secret) | Railway Bucket secret key |
| `MSSQL_PID` | MSSQL | Express | Edition. Express = free for production (10 GB per database, about 1.4 GB buffer pool, 4 cores). Developer = all features but free only for development and testing, not production. Standard or Enterprise = only with your own licence (or a product key) |
| `MSSQL_USER` | MSSQL | (secret) | Admin login name (connection info) |
| `ACCEPT_EULA` | MSSQL | Y | Accept the SQL Server license terms (required by the image). Y = you accept https://go.microsoft.com/fwlink/?linkid=857698 |
| `MSSQL_PUBLIC_HOST` | MSSQL | - | Host for connections from outside Railway (TCP proxy). Use with MSSQL_PUBLIC_PORT, in SSMS as host,port |
| `MSSQL_PUBLIC_PORT` | MSSQL | - | Port for connections from outside Railway (TCP proxy) |
| `MSSQL_SA_PASSWORD` | MSSQL | (secret) | Password of the sa (system administrator) login. Generated with upper case, lower case and digits so it meets the SQL Server password policy. Changing it later does not change the stored password: use ALTER LOGIN sa WITH PASSWORD instead |
| `MSSQL_PRIVATE_HOST` | MSSQL | - | Host for other services in this project (private network, port 1433) |
| `MSSQL_MEMORY_LIMIT_MB` | MSSQL | 2048 | Maximum memory SQL Server may use, in MB. SQL Server needs at least 2048 MB. Raise it on bigger plans and keep it below the service memory limit |
| `MSSQL_CONNECTION_STRING` | MSSQL | - | ADO.NET connection string for other services in this project (private network) |
| `MSSQL_PUBLIC_CONNECTION_STRING` | MSSQL | - | ADO.NET connection string from outside Railway (TCP proxy) |

## Configuration

- **Start command:** `/bin/sh -c "printenv BACKUP_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Start command:** `/opt/mssql/bin/launch_sqlservr.sh /opt/mssql/bin/sqlservr -T1800`
- **TCP Proxies:** 1433
- **Volume:** `/var/opt/mssql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/microsoft-sql-server-2022-cu27)
