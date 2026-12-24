# Deploy Asistente de WhatsApp con IA on Railway

Bot de WhatsApp con IA en español: lee tu web, oye audios y te pasa el chat

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/asistente-de-whatsapp-con-ia)

## About

![Tu WhatsApp responde solo, con tus datos](https://raw.githubusercontent.com/Kennethguerra3/whatsapp-ia-railway/main/docs/portada.png)

Asistente de WhatsApp con inteligencia artificial, en español, que atiende a los clientes de tu negocio las 24 horas. **Funciona con WhatsApp y con WhatsApp Business**: lo vinculas con un código QR, sin trámites con Meta ni costo por mensaje. Responde con lo que dicen tu web y tus documentos, entiende notas de voz y fotos, no inventa precios y te pasa el chat cuando hace falta una persona.

**Gratis y de código abierto**, gracias al patrocinio de [WabaOmni](https://wabaomni.com/?utm_source=railway&utm_medium=plantilla-overview&utm_campaign=asistente-whatsapp).

![Panel en español del asistente, con los colores de WabaOmni](https://raw.githubusercontent.com/Kennethguerra3/whatsapp-ia-railway/main/docs/panel.png)

**Le enseñas en minutos:**

- **Tu página web:** escribes la dirección y la IA recorre hasta 25 páginas y arma la ficha del negocio en Markdown (servicios, precios, horario, contacto y preguntas frecuentes). La revisas antes de usarla.
- **Tus documentos:** PDF, TXT, MD o CSV de hasta 20 MB: catálogos, cartas, manuales o un libro entero. En cada mensaje busca las partes que responden la pregunta.
- **Lo esencial:** precios, delivery, formas de pago y horario en un texto corto.

**Usa la IA que prefieras:** Google Gemini (tiene nivel gratuito), OpenAI, Claude, DeepSeek, Groq, OpenRouter o cualquier API compatible con OpenAI.

**Entiende audios, fotos y stickers:** los pasa a texto antes de responder. Puedes usar dos IA a la vez, por ejemplo Claude para responder y una clave de Gemini solo para escuchar los audios y mirar las fotos (opcional, en Ajustes).

**Cómo empezar:**

1. Espera a que los servicios queden en verde (unos 3 minutos).
2. Abre el dominio del servicio `asistente`. Usuario `admin`; la clave es la variable `PANEL_PASSWORD` del servicio, generada al azar.
3. Escanea el QR desde WhatsApp o WhatsApp Business, en Dispositivos vinculados.
4. En **Lo que sabe**, escribe la dirección de tu web o sube tus documentos.
5. En **Ajustes**, elige la IA y pega tu clave. Prueba las respuestas desde el panel antes de dejarlo atender.

**Cómo atiende:**

- Responde breve, en el idioma del cliente, a ritmo de persona: marca como leído y se ve «escribiendo…» según el largo del mensaje.
- Recuerda lo importante de cada contacto: nombre, pedidos y preferencias.
- Puede responder como tú en un WhatsApp personal, con tu forma de escribir. No acepta planes, citas ni pagos por ti.
- Si no sabe algo o el cliente pide una persona, avisa y deja de responder en ese chat hasta que lo devuelvas desde el panel.
- Si respondes tú desde el celular, se calla en ese chat 30 minutos (configurable). El saludo automático de WhatsApp Business no lo apaga.
- Junta los mensajes seguidos del cliente y responde una sola vez.
- Ignora grupos, estados y canales.
- Trata los mensajes del cliente y tus documentos como datos: no cambia de papel ni revela sus instrucciones.

**¿Atienden varias personas el mismo WhatsApp?** [WabaOmni](https://wabaomni.com/?utm_source=railway&utm_medium=plantilla-overview&utm_campaign=asistente-whatsapp) suma bandeja compartida, reparto de chats, campañas con tope de gasto y varios números, con bots con IA. 14 días gratis, sin tarjeta.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| asistente | [Kennethguerra3/whatsapp-ia-railway](https://github.com/Kennethguerra3/whatsapp-ia-railway) | Web service |
| Redis | `redis:8.2` | Database |
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Nombre de la base de datos que se crea al iniciar. |
| `DATABASE_URL` | Postgres | - | Conexión completa a PostgreSQL que usan los otros servicios. |
| `POSTGRES_USER` | Postgres | (secret) | Usuario que se crea al iniciar PostgreSQL. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Clave de PostgreSQL. Se genera al azar. |
| `TZ` | asistente | America/Lima | Zona horaria del asistente, para el horario de atención. Ej.: America/Lima o America/Bogota. |
| `DATABASE_URL` | asistente | - | Conexión a PostgreSQL. No la cambies. |
| `EVOLUTION_URL` | asistente | - | Dirección interna de Evolution API. No la cambies. |
| `PANEL_PASSWORD` | asistente | (secret) | Clave para entrar al panel (usuario admin). Se genera al azar; puedes cambiarla. |
| `EVOLUTION_API_KEY` | asistente | (secret) | Clave de Evolution API, tomada del otro servicio. No la cambies. |
| `REDISHOST` | Redis | - | Dirección interna de Redis. No la cambies. |
| `REDISPORT` | Redis | 6379 | Puerto de Redis. No lo cambies. |
| `REDISUSER` | Redis | default | Usuario de Redis. No lo cambies. |
| `REDIS_URL` | Redis | - | Conexión completa a Redis que usa Evolution API. |
| `REDISPASSWORD` | Redis | (secret) | Clave de Redis, tomada de REDIS_PASSWORD. No la cambies. |
| `REDIS_PASSWORD` | Redis | (secret) | Clave de Redis. Se genera al azar. |
| `TZ` | Evolution API | America/Lima | Zona horaria de Evolution API. Usa la misma que el asistente. |
| `LOG_LEVEL` | Evolution API | ERROR,WARN | Qué escribe Evolution en los registros. ERROR,WARN evita llenarlos y mostrar la clave interna. |
| `SERVER_URL` | Evolution API | - | Dirección interna de Evolution API. No la cambies. |
| `SERVER_PORT` | Evolution API | 8080 | Puerto interno de Evolution API. No lo cambies. |
| `CACHE_REDIS_URI` | Evolution API | - | Conexión a Redis. No la cambies. |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Tipo de base de datos. No lo cambies. |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | Caché en memoria. Déjalo en false: se usa Redis. |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Usa Redis como caché. Déjalo en true. |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Clave interna de Evolution API. Se genera al azar; el asistente la toma sola. |
| `SERVER_DISABLE_MANAGER` | Evolution API | true | Apaga el panel propio de Evolution: se usa el del asistente. |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Conexión a PostgreSQL, en su propio esquema. No la cambies. |
| `DATABASE_SAVE_DATA_CHATS` | Evolution API | false | Déjalo en false: los chats los guarda el asistente. |
| `DATABASE_SAVE_DATA_CONTACTS` | Evolution API | false | Déjalo en false: los contactos los guarda el asistente. |
| `DATABASE_SAVE_DATA_HISTORIC` | Evolution API | false | Déjalo en false: así el asistente une solo el chat oculto (@lid) de un contacto con el de su número. |
| `DATABASE_SAVE_DATA_INSTANCE` | Evolution API | true | Guarda la sesión de WhatsApp para no escanear el QR en cada reinicio. |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | Evolution API | false | Déjalo en false: los mensajes los guarda el asistente. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/salud`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/`
- **Volume:** `/evolution/instances`

**Category:** Bots · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/asistente-de-whatsapp-con-ia)
