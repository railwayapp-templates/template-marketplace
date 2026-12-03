# Deploy Android phone  Cloud on Railway

Android 15 emulator in your browser with APK installs and persistent data.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/android-cloud)

## About

Android Cloud is a browser-controlled Android 15 emulator for testing APKs on Railway. Sign in to your hosted phone, install apps from the web catalog or upload an APK, and control Android from the same browser tab. A persistent Railway volume keeps installed apps and their local data when you redeploy the service.

One Railway service runs the Android emulator and its web console. The template gives it a Railway HTTPS domain, a persistent volume mounted at `/storage`, and a unique password for browser sign-in. Each new deployment of the template has its own Android device, storage, and credentials. Everything runs in your Railway project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| android-cloud-railway | [XavTo/android-cloud-template](https://github.com/XavTo/android-cloud-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `USERNAME` | (secret) | Browser sign-in name. Use letters, numbers, dots, underscores or hyphens. |
| `ANDROID_ACCESS_PASSWORD` | (secret) | - |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/storage`

**Category:** Other · **Languages:** Python, Shell, JavaScript, CSS, HTML, C, Dockerfile

[View on Railway →](https://railway.com/deploy/android-cloud)
