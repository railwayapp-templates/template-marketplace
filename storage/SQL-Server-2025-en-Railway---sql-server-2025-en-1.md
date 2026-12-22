# Deploy SQL Server 2025 en Railway on Railway

SQL Server 2025 listo para producción, con backups a R2 y apagado seguro

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sql-server-2025-en-1)

## About

**SQL Server 2025 listo para producción, con backups diarios verificados, apagado seguro y recuperación ante fallos. Desplegado en 10 minutos.**

---

Railway construye la imagen desde el `Dockerfile` del repositorio y monta un volumen persistente en `/var/opt/mssql` que sobrevive a los despliegues. El servicio queda en la red privada del proyecto, así que tus aplicaciones en Railway se conectan sin exponerlo; para entrar desde fuera abres un proxy TCP.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SqlServer2025Docker | [Kennethguerra3/SqlServer2025Docker](https://github.com/Kennethguerra3/SqlServer2025Docker) | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MSSQL_SA_PASSWORD` | (secret) |

## Configuration

- **Volume:** `/var/opt/mssql`

**Category:** Storage · **Languages:** Shell, TSQL, Dockerfile

[View on Railway →](https://railway.com/deploy/sql-server-2025-en-1)
