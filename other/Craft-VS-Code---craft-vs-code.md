# Deploy Craft VS Code on Railway

craft apps running on your browser, fully utilizing your device's capacity.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/craft-vs-code)

## About

Craft VS Code deploys the storytold [craft apps](https://getartcraft.com/apps) (PhotoCraft, VectorCraft, LightCraft, FilmCraft, EffectCraft, etc.) running in VS Code with 2 massive benefits.
1. You can now take advantage of your powerful tablet or iPad to run the applications thanks to WebAssembly.
2. You can coordinate between all the apps using 1 AI agent session in VS Code.

Craft VS Code runs as one container from the Docker image `hayone/craft-code:vscode`. The container includes VS Code (code-server), the relay that connects Claude Code to the apps, and the craft apps' web pages. Railway gives the container an HTTPS address and a volume at `/home/coder`. The volume keeps your projects, your extensions and your Claude Code sign-in when the container restarts. Railway makes a random password for each deploy, and you find the password under the service's Variables. The first start takes a few minutes, because the container installs the newest Claude Code and Craft Apps extensions.

Craft VS Code needs the Railway Hobby plan or higher. The studio uses more than 1 GB of memory with one app open, and the Free and Trial plans allow only 1 GB of memory and a 0.5 GB volume. On the Hobby plan, Railway gives the volume 5 GB.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| craft-vscode | `hayone/craft-code:vscode` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PASSWORD` | (secret) | Password for basic authentication. |
| `CRAFT_APPS` | photocraft,vectorcraft,lightcraft,filmcraft,effectcraft,wordcraft,gridcraft,deckcraft | The apps that VS Code lists, with commas between them. Remove an app to hide the app. All the apps: photocraft,vectorcraft,lightcraft,filmcraft,effectcraft,wordcraft,gridcraft,deckcraft |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/coder`

**Category:** Other

[View on Railway →](https://railway.com/deploy/craft-vs-code)
