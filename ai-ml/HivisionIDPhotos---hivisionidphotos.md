# Deploy HivisionIDPhotos on Railway

AI ID photo maker: background removal and standard sizes on CPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hivisionidphotos)

## About

[HivisionIDPhotos](https://github.com/Zeyi-Lin/HivisionIDPhotos) makes ID and passport photos from an ordinary portrait: it detects the face, cuts out the person, replaces the background and crops to standard sizes, all with lightweight models that run on CPU.

This template runs the official `linzeyi/hivision_idphotos:v1.3.1` image, which serves the Gradio web UI on port 7860 with the matting models built in. There is no account or setup: open the URL, upload a photo, pick a size and background color and download the result. Photos are processed in memory and not stored.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HivisionIDPhotos | `linzeyi/hivision_idphotos:v1.3.1` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hivisionidphotos)
