# Deploy MobSF on Railway

Mobile app security scanner for Android, iOS and Windows apps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mobsf)

## About

[MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) (Mobile Security Framework) is an automated tool for static and dynamic analysis, malware analysis and security assessment of Android, iOS and Windows mobile apps.

This template runs the official `opensecurity/mobile-security-framework-mobsf:latest` image with a persistent volume at `/home/mobsf/.MobSF`, so uploads, scan results and the database survive redeploys. The web UI is protected by a login: the username is `mobsf` and the password is generated for you and stored in the `DJANGO_SUPERUSER_PASSWORD` variable of the service (Variables tab).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MobSF | `opensecurity/mobile-security-framework-mobsf:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DJANGO_SUPERUSER_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/mobsf/.MobSF`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mobsf)
