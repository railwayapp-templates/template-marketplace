# Deploy Spring Boot on Patched Corretto 21 on Railway

Spring Boot 4 starter on Corretto 21, Java4Shell patched

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/spring-boot-on-patched-corretto-21)

## About

Spring Boot 4.1.2 starter that runs on Amazon Corretto 21.0.13.1.2, the build that fixes Java4Shell (CVE-2026-114938), the pre-auth RCE flaw in OpenJDK's Base64 decoder disclosed on 17 November 2026. Both the build and runtime stages of the Dockerfile pin that exact Corretto build by tag and digest. Includes a small REST API, an actuator health endpoint at /actuator/health, and a /api/runtime endpoint that reports the JVM actually running, so you can prove the deployed service is on the patched build.

Verified locally before publishing: full Maven build and tests pass on Corretto 21.0.13.1.2, the app boots, the health endpoint returns UP, and /api/runtime confirms Java 21.0.13.1 from 2026-11-17. Live verified on Railway on 19 November 2026: a test deploy built cleanly, passed the /actuator/health check, and GET /api/runtime confirmed the patched Corretto build, java.version 21.0.13.1 from Amazon.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| spring-boot-corretto-patched | [AdeelAhmedKhan/spring-boot-corretto-patched](https://github.com/AdeelAhmedKhan/spring-boot-corretto-patched) | Web service |

## Configuration

- **Healthcheck:** `/actuator/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** Java, Dockerfile

[View on Railway →](https://railway.com/deploy/spring-boot-on-patched-corretto-21)
