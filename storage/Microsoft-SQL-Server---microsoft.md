# Deploy Microsoft SQL Server on Railway

SQL Server 2025 Express (MSSQL) on a volume, fixed to run on Railway disks

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/microsoft)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/microsoft?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=microsoft)

[Microsoft SQL Server](https://www.microsoft.com/sql-server) (MSSQL) is Microsoft's relational database, the usual backend for .NET, Entity Framework and many business apps. This template runs SQL Server 2025 on Railway with a persistent volume, a first database, and a TCP proxy for SSMS, Azure Data Studio and sqlcmd.

This is a community template, not made or supported by Microsoft.

SQL Server's official image does not start cleanly on a Railway volume. Railway mounts the volume owned by root while SQL Server runs as its own user, and the volume's disk reports 16 KB sectors, which SQL Server doesn't support: it logs "misaligned log IOs" while opening `master` and then crashes. Each crash also writes a full memory dump of about 1 GB to the volume, so a few restarts fill it.

This template fixes all of that. A small entrypoint gives the volume to the SQL Server user, turns on trace flag 1800 (Microsoft's fix for disks with large sectors, which aligns log writes to 4 KB), and keeps crash dumps small. On a plan with too little memory it does not crash-loop: it logs a message saying what to change and waits.

**Connect from another service:** reference `${{MSSQL.MSSQL_URL}}` or, for .NET, `${{MSSQL.MSSQL_CONNECTION_STRING}}`. Both use Railway's private network.

**Connect from your computer:** use `MSSQL_PUBLIC_CONNECTION_STRING`, or in SSMS enter the server as `host,port` from the TCP proxy (for example `tramway.proxy.rlwy.net,12345`), SQL Server Authentication, login `sa`, the password from `MSSQL_SA_PASSWORD`, and tick **Trust server certificate**.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MSSQL | `ghcr.io/two-workspaces/mssql:d41d9d6` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MSSQL_DB` | railway | Database created on first boot |
| `MSSQL_PID` | Express | Edition: Express (free), Developer (free, not for production), or a product key |
| `MSSQL_URL` | - | URL for other services in this project, over the private network |
| `ACCEPT_EULA` | Y | Accepts the SQL Server license terms, which SQL Server requires before it starts |
| `MSSQL_PUBLIC_URL` | - | URL from outside Railway, through the TCP proxy |
| `MSSQL_SA_PASSWORD` | (secret) | Password of the sa admin login, set on first boot |
| `MSSQL_CONNECTION_STRING` | - | ADO.NET connection string for .NET services in this project |
| `MSSQL_PUBLIC_CONNECTION_STRING` | - | ADO.NET connection string from outside Railway (SSMS, Azure Data Studio, sqlcmd) |

## Configuration

- **TCP Proxies:** 1433
- **Volume:** `/var/opt/mssql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/microsoft)
