# Deploy WorkAdventure on Railway

Virtual office with proximity video chat on a customizable 2D map

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/workadventure)

## About

WorkAdventure is an open-source virtual office where your team gathers on a customizable 2D map. Each person controls a pixel-art avatar, and walking up to someone instantly opens a video and audio call with them. Maps can include meeting rooms, embedded websites, whiteboards and quiet zones, so remote teams get the casual conversations of a real office.

WorkAdventure is made of several Node.js services: a front end and WebSocket server, a back end that holds room state, a map storage service, a chat upload service and a favicon service, all backed by Redis. The official setup routes them with Traefik, which reads the Docker socket. Railway has no Docker socket, so this template replaces Traefik with a small Caddy proxy that routes requests by path and adds a shared site password. Video calls run directly between browsers over WebRTC, which works best with an external TURN server because Railway does not support UDP.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| uploader | `thecodingmachine/workadventure-uploader:v1.34.4` | Worker |
| back | `thecodingmachine/workadventure-back:v1.34.4` | Worker |
| Redis | `redis:8.2` | Database |
| icon | `matthiasluedtke/iconserver:v3.21.0` | Worker |
| play | `thecodingmachine/workadventure-play:v1.34.4` | Worker |
| mapstorage | `thecodingmachine/workadventure-map-storage:v1.34.4` | Database |
| proxy | [sukrutnrvd/workadventure-railway](https://github.com/sukrutnrvd/workadventure-railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_HOST` | uploader | - | Uploaded chat files are stored in Redis when no S3 bucket is configured |
| `REDIS_PORT` | uploader | - | Redis port |
| `UPLOADER_URL` | uploader | - | Public URL of the upload service |
| `REDIS_PASSWORD` | uploader | (secret) | Redis password |
| `ENABLE_CHAT_UPLOAD` | uploader | true | Allows sending files in the chat; must match play and back |
| `UPLOAD_MAX_FILESIZE` | uploader | 10485760 | Maximum upload size in bytes (10485760 = 10 MB) |
| `PLAY_URL` | back | - | Public URL of the app |
| `JITSI_URL` | back | meet.jit.si | Jitsi server for meeting room areas; the public server limits embedded calls to 5 minutes |
| `REDIS_HOST` | back | - | Redis host on the private network |
| `REDIS_PORT` | back | - | Redis port |
| `SECRET_KEY` | back | (secret) | Shared secret for signing tokens; play and mapstorage reference this value |
| `ENABLE_CHAT` | back | true | Enables the proximity chat (messages are not stored) |
| `MAX_PER_GROUP` | back | 4 | Maximum number of people in one proximity video bubble |
| `REDIS_PASSWORD` | back | (secret) | Redis password |
| `MAP_STORAGE_URL` | back | - | gRPC address of the map storage service |
| `ENABLE_MAP_EDITOR` | back | false | In-game map editor; keep off while there are no personal logins, or anyone could edit maps |
| `ENABLE_CHAT_UPLOAD` | back | true | Allows sending files in the chat |
| `PUBLIC_MAP_STORAGE_URL` | back | - | Map storage as seen by browsers |
| `INTERNAL_MAP_STORAGE_URL` | back | - | Map storage over the private network |
| `STORE_VARIABLES_FOR_LOCAL_MAPS` | back | true | Keeps map variables (e.g. door states) in Redis across restarts |
| `REDISHOST` | Redis | - | Redis host on Railway's private network; other services reference this value |
| `REDISPORT` | Redis | 6379 | Port Redis listens on |
| `REDISUSER` | Redis | default | Redis username; "default" is the built-in user that the password applies to |
| `REDIS_URL` | Redis | - | Full connection string over the private network |
| `REDISPASSWORD` | Redis | (secret) | Password for connecting, mirrors REDIS_PASSWORD; referenced by play, back and uploader |
| `REDIS_PASSWORD` | Redis | (secret) | Password Redis requires, 32 random letters generated per deploy |
| `PORT` | icon | 8080 | Port the favicon service listens on; set explicitly because Railway may inject a different PORT |
| `API_URL` | play | - | gRPC address of the back service |
| `ICON_URL` | play | /icon | Path of the favicon service behind the proxy |
| `FRONT_URL` | play | / | Path of the game front end |
| `JITSI_URL` | play | meet.jit.si | Jitsi server for meeting room areas; must match the back service |
| `PUSHER_URL` | play | - | Public URL of the app, with trailing slash |
| `REDIS_HOST` | play | - | Redis host on the private network |
| `REDIS_PORT` | play | - | Redis port |
| `SECRET_KEY` | play | (secret) | Same secret as the back service |
| `ENABLE_CHAT` | play | true | Enables the proximity chat (messages are not stored) |
| `UPLOADER_URL` | play | /uploader | Path of the chat upload service behind the proxy |
| `MAX_PER_GROUP` | play | 4 | Maximum number of people in one proximity video bubble; must match the back service |
| `REDIS_PASSWORD` | play | (secret) | Redis password |
| `START_ROOM_URL` | play | /_/global/workadventure.github.io/map-starter-kit/office.tmj | Map visitors land on; for an uploaded map use a path like /~/office.wam |
| `DISABLE_ANONYMOUS` | play | false | Keep false; true only works with an OpenID Connect provider configured |
| `ENABLE_MAP_EDITOR` | play | false | In-game map editor; must match the back service |
| `ENABLE_CHAT_UPLOAD` | play | true | Allows sending files in the chat |
| `MAX_USERNAME_LENGTH` | play | (secret) | Maximum length of player names |
| `MAP_STORAGE_API_TOKEN` | play | (secret) | Token play and mapstorage use to call each other; same as the shared secret |
| `PUBLIC_MAP_STORAGE_URL` | play | - | Map storage as seen by browsers |
| `INTERNAL_MAP_STORAGE_URL` | play | - | Map storage over the private network |
| `API_URL` | mapstorage | - | gRPC address of the back service |
| `PUSHER_URL` | mapstorage | - | Public URL of the app, with trailing slash |
| `SECRET_KEY` | mapstorage | (secret) | Same secret as the back service |
| `PATH_PREFIX` | mapstorage | /map-storage | Path the proxy serves map storage under |
| `AUTHENTICATION_USER` | mapstorage | (secret) | Username for the map management page |
| `AUTHENTICATION_TOKEN` | mapstorage | (secret) | API key to enter in the map-starter-kit upload settings |
| `MAP_STORAGE_API_TOKEN` | mapstorage | (secret) | Token play and mapstorage use to call each other; same as the shared secret |
| `ENTITY_COLLECTION_URLS` | mapstorage | - | Furniture catalogs offered in the map editor |
| `AUTHENTICATION_PASSWORD` | mapstorage | (secret) | Password for the map management page; separate from the site password |
| `ENABLE_BASIC_AUTHENTICATION` | mapstorage | true | Protects the map management page at /map-storage/ with a username and password |
| `ENABLE_BEARER_AUTHENTICATION` | mapstorage | true | Lets the map-starter-kit upload command authenticate with an API key |
| `PORT` | proxy | 8080 | Port Caddy listens on; must match the public domain's target port |
| `BACK_HOST` | proxy | - | Private hostname of the back service, served under /api |
| `ICON_HOST` | proxy | - | Private hostname of the favicon service, served under /icon |
| `PLAY_HOST` | proxy | - | Private hostname of the play service (game front end and WebSockets) |
| `ACCESS_USER` | proxy | (secret) | Username everyone enters to open the site; letters, digits, '.', '_' and '-' only |
| `UPLOADER_HOST` | proxy | - | Private hostname of the chat upload service, served under /uploader |
| `ACCESS_PASSWORD` | proxy | (secret) | Shared password for the site; changing it signs everyone out; leave empty to make the site public |
| `MAP_STORAGE_HOST` | proxy | - | Private hostname of the map storage service, served under /map-storage |
| `ACCESS_COOKIE_MAX_AGE` | proxy | 2592000 | How long a login lasts in the same browser, in seconds (2592000 = 30 days) |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/maps`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/workadventure)
