# Deploy colonia-plantilla on Railway

Servidor propio de Colonia, siempre encendido y sincronizado con tu PC.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/colonia-plantilla)

## About

Colonia es un equipo de agentes que trabaja en tu ordenador. Esta plantilla despliega tu propio servidor de Colonia: encendido las 24 horas, con disco permanente en `/data`, dirección pública HTTPS y una clave de acceso generada solo para ti.

El servicio arranca la imagen `ghcr.io/ingenierobinario/colonia-railway`, construida desde el repositorio público [colonia-railway](https://github.com/ingenierobinario/colonia-railway). Railway comprueba `/health` antes de dar el despliegue por bueno. Los proyectos, las notas y la identidad del servidor viven en el volumen y se conservan entre reinicios y actualizaciones.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| colonia | `ghcr.io/ingenierobinario/colonia-railway:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `COLONIA_TOKEN` | (secret) | - |
| `COLONIA_PAIR_CODE` | - | Código de emparejamiento que trae el botón de Colonia (?COLONIA_PAIR_CODE=). Déjalo vacío: sin él, el servidor escribe una clave de un solo uso en sus Deploy Logs. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/colonia-plantilla)
