# Deploy Odoo 19 en español para Perú on Railway

Odoo 19 en español con contabilidad peruana, soles y hora de Lima listos

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/odoo-19-en-espanol-para-peru)

## About

Odoo 19 Community en español, con la empresa ya configurada en Perú: moneda en soles (PEN), hora de Lima y el plan contable peruano instalado. Entras y empiezas a trabajar, sin asistentes en inglés ni configuración inicial.

La plantilla crea dos servicios unidos por la red privada de Railway:

- **odoo**: Odoo 19 Community (imagen oficial), con sus adjuntos en un volumen persistente.
- **Postgres**: la base de datos PostgreSQL de Railway, sin exposición a internet.

En el primer arranque la plantilla:

1. Crea la base de datos en **Español (PE)**.
2. Configura la empresa en **Perú**, con moneda **PEN** y zona horaria **America/Lima**.
3. Instala la localización peruana `l10n_pe`: plan contable peruano, impuestos (IGV), tipos de documento, RUC y DNI, bancos y los 1.875 distritos del Perú.
4. Desactiva el gestor de bases de datos, para que nadie pueda crear, copiar ni borrar bases desde internet.

Cómo entrar:

1. Espera a que el servicio `odoo` quede en verde. El primer arranque tarda unos 5 minutos.
2. Abre el dominio del servicio `odoo`.
3. Usuario: `admin`. Clave: la variable `ODOO_ADMIN_PASSWORD` del servicio `odoo`, que se genera al azar en cada despliegue.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| odoo | [Kennethguerra3/odoo-peru-railway](https://github.com/Kennethguerra3/odoo-peru-railway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DB_USER` | odoo | (secret) |
| `DB_PASSWORD` | odoo | (secret) |
| `ODOO_ADMIN_PASSWORD` | odoo | (secret) |
| `ODOO_MASTER_PASSWORD` | odoo | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/odoo`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/odoo-19-en-espanol-para-peru)
