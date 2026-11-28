# Deploy AdScope on Railway

Atribución de ventas y UTMs de Meta Ads, con tu propio servidor

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/adscope)

## About

AdScope es una herramienta de atribución para tiendas que venden con anuncios de Meta. Une cada venta con la campaña, el conjunto y el anuncio que la trajo, y muestra gasto, ventas, ROAS y ganancia neta en un solo panel. Corre en tu propio servidor, con tus datos y sin mensualidad a terceros.

Al desplegar el template, Railway instala AdScope, le genera una URL pública y crea un volumen persistente en /data donde se guardan tus ventas, clics y gastos. Solo tenés que elegir una contraseña (APP_PASSWORD) para entrar. Una vez adentro, un tutorial paso a paso te guía para crear tu app de Meta, conectar tus anuncios y enlazar tu tienda. No necesitás saber programar ni configurar servidores.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| track-utm | [ecomm2323-droid/track-utm](https://github.com/ecomm2323-droid/track-utm) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Puerto interno de la app. Dejalo en 8080. |
| `APP_URL` | - | URL pública de tu app. Se completa sola, no la cambies. |
| `DATA_DIR` | /data | Carpeta del disco donde se guardan tus datos. Dejalo en /data. |
| `META_APP_ID` | pendiente | Identificador de tu app de Meta (lo vas a tener en el paso 1 del tutorial) |
| `APP_PASSWORD` | (secret) | Contraseña que inventas para entrar a tu panel |
| `META_APP_SECRET` | (secret) | Clave secreta de tu app de Meta |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** TypeScript, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/adscope)
