# Deploy LibreTranslate on Railway

Self-hosted, offline machine translation API with a web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/libretranslate-4)

## About

[LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) is a free, open-source machine translation API powered by Argos Translate. It runs fully offline on your own server, with a simple web UI and a JSON API.

This template runs the official `libretranslate/libretranslate:latest` image with a volume at `/home/libretranslate/.local` for the language models. To keep memory and first-boot time reasonable, the start command loads English, Spanish, French, German, Italian, Portuguese, Russian, Chinese and Japanese with 2 workers. The first boot downloads these models (a few minutes) to the volume; each restart checks for missing or updated models. To change languages, edit `--load-only` in the service's start command.

The API is public and has no API key by default. Use `--api-keys` and the `ltmanage keys` command if you want to restrict it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LibreTranslate | `libretranslate/libretranslate:latest` | Web service |

## Configuration

- **Start command:** `/app/scripts/entrypoint.sh --host 0.0.0.0 --port 5000 --threads 2 --update-models --load-only en,es,fr,de,it,pt,ru,zh,ja`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/libretranslate/.local`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/libretranslate-4)
