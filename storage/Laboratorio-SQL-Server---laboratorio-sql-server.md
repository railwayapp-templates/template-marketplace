# Deploy Laboratorio SQL Server on Railway

SQL Server 2022 con escritorio web: DBeaver, VS Code y sqlcmd listos

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laboratorio-sql-server)

## About

SQL Server 2022 junto a un escritorio Linux que se abre en el navegador, con DBeaver, Visual Studio Code y sqlcmd listos para usar. Sirve para practicar, dar clases o probar consultas sin instalar nada en tu PC.

*SQL Server 2022 with a browser desktop (DBeaver, VS Code and sqlcmd). Nothing to install.*

La plantilla crea dos servicios unidos por la red privada de Railway:

- **sqlserver**: SQL Server 2022 (Developer), con sus datos en un volumen persistente. No queda expuesto a internet.
- **escritorio**: escritorio Xfce en el navegador, protegido con usuario y clave, en español y con hora de Lima. Trae DBeaver con la conexión ya creada, VS Code con la extensión oficial de SQL Server y sqlcmd con el atajo `sqlab`.

Cómo entrar:

1. Espera a que los dos servicios estén en verde.
2. Abre el dominio del servicio `escritorio`.
3. Entra con el usuario `admin` y la clave de la variable `PASSWORD` del servicio `escritorio`.
4. En DBeaver, conecta a "Laboratorio SQL Server" con el usuario `sa` y la clave de la variable `MSSQL_SA_PASSWORD` del servicio `sqlserver`. En la terminal basta con escribir `sqlab`.

Las claves se generan al azar en cada despliegue.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| escritorio | [Kennethguerra3/sqlserver-lab-railway](https://github.com/Kennethguerra3/sqlserver-lab-railway) | Web service |
| sqlserver | [Kennethguerra3/SqlServer2022Docker](https://github.com/Kennethguerra3/SqlServer2022Docker) | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `TZ` | escritorio | America/Lima |
| `PORT` | escritorio | 3000 |
| `PASSWORD` | escritorio | (secret) |
| `CUSTOM_USER` | escritorio | (secret) |
| `SQLSERVER_PORT` | escritorio | 1433 |
| `SQLSERVER_USER` | escritorio | (secret) |
| `SQLSERVER_PASSWORD` | escritorio | (secret) |
| `ACCEPT_EULA` | sqlserver | Y |
| `MSSQL_SA_PASSWORD` | sqlserver | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`
- **Volume:** `/var/opt/mssql`

**Category:** Storage · **Languages:** Dockerfile, Vim Snippet, Shell, TSQL

[View on Railway →](https://railway.com/deploy/laboratorio-sql-server)
