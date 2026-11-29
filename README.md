# Relaticle for TerraMaster TOS

Relaticle is a self-hosted CRM. This package follows the upstream self-hosting model with PostgreSQL, Redis, and the application container.

- Upstream: https://relaticle.com/developers/self-hosting
- Image: manukminasyan/relaticle:b303d72
- TOS port: 10188 (container port 8080)
- Architectures: linux/amd64 and linux/arm64

The Compose file persists application storage, PostgreSQL, and Redis data. The APP_KEY and database password shown are precheck placeholders; replace them before exposing the service publicly.

This repository contains TerraMaster packaging and deployment documentation only; it is not a claim of TerraMaster approval.
