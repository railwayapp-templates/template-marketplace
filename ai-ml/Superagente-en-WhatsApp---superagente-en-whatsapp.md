# Deploy Superagente en WhatsApp on Railway

Puede desde desarrollar sistemas hasta operar tu negocio día a día.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/superagente-en-whatsapp)

## About

Superagente en WhatsApp es un agente de IA que vive en tu WhatsApp y trabaja codo a codo contigo. Funciona con Claude Code (y también con Codex, Gemini u OpenCode), así que no solo conversa: diseña y construye sistemas, se conecta a tus servicios, acompaña tus procesos y opera tu negocio día a día. Solo conecta tu IA y WhatsApp: un par de clics y lo tienes funcionando.

El template crea dos servicios: `waha`, que mantiene la sesión de WhatsApp (privado, sin acceso desde internet), y `superagent`, que incluye el agente, Claude Code, Codex, Gemini CLI, OpenCode y un panel web. Cada uno tiene su volumen, así que la sesión de WhatsApp, la base de datos y las credenciales cifradas se conservan entre deploys. Los secretos se generan solos.

Después del deploy:

1. Abre el dominio del servicio `superagent` y crea tu cuenta.
2. **Conecta Claude** con tu suscripción (Pro o Max), o usa otro motor desde **Motores de IA**: Claude con clave de API, Codex con tu ChatGPT, Gemini (con capa gratis) u OpenCode con DeepSeek, MiniMax, Kimi u OpenRouter.
3. **Conecta WhatsApp** escaneando el QR con el teléfono del número del agente.
4. Verifica tu número personal y el agente te escribe para configurarse contigo.

Todo lo demás se configura conversando con él por WhatsApp. El panel queda para revisar chats (con fotos, audios, videos y PDF a la vista), equipo, decisiones, motores y consumo.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| superagent | `ghcr.io/matiasbarrigadev/superagent:latest` | Web service |
| waha | `devlikeapro/waha:gows-2026.10.1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | superagent | America/Argentina/Buenos_Aires | Zona horaria del agente (por ejemplo America/Argentina/Buenos_Aires). Se puede cambiar después conversando con él. |
| `PORT` | superagent | 8080 | Puerto en el que escucha el panel y el gateway. Dejalo en 8080. |
| `WAHA_API_KEY` | superagent | (secret) | Clave de la API de WhatsApp (WAHA). Se toma sola del servicio waha: no la cambies. |
| `SUPERAGENT_SETUP_CODE` | superagent | - | Código para crear la cuenta del Propietario en el panel. Se genera solo; solo se pide pasadas las primeras 2 horas. |
| `SUPERAGENT_SETUP_LINK` | superagent | - | Link directo al setup del panel, con el código incluido. Abrilo para crear tu cuenta. |
| `PORT` | waha | 3000 | Port WAHA listens on. Must be 3000: superagent connects to waha.railway.internal:3000. |
| `WAHA_API_KEY` | waha | (secret) | API key that protects the WAHA REST API. Generated automatically; superagent reads it. |
| `WAHA_PRINT_QR` | waha | False | Prints the WhatsApp QR code in the logs. Disabled by default. |
| `WAHA_DASHBOARD_ENABLED` | waha | False | Enables the WAHA web dashboard. Disabled by default. |
| `WAHA_DASHBOARD_PASSWORD` | waha | (secret) | Password for the WAHA dashboard. Generated automatically. |
| `WAHA_DASHBOARD_USERNAME` | waha | (secret) | Username for the WAHA dashboard login. |
| `WHATSAPP_DEFAULT_ENGINE` | waha | GOWS | WhatsApp engine used by default for new sessions. |
| `WHATSAPP_SWAGGER_ENABLED` | waha | False | Enables the Swagger API docs page. Disabled by default. |
| `WHATSAPP_SWAGGER_PASSWORD` | waha | (secret) | Password for the Swagger docs. Generated automatically. |
| `WHATSAPP_SWAGGER_USERNAME` | waha | (secret) | Username for the Swagger docs login. |
| `WHATSAPP_RESTART_ALL_SESSIONS` | waha | True | Restarts all WhatsApp sessions when the container starts. |

## Configuration

- **Healthcheck:** `/salud`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/app/.sessions`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/superagente-en-whatsapp)
