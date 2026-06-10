# Alfresco Community hardened Docker Compose

This repository contains a *hardened* Docker Compose deployment for Alfresco Community. It is based on the upstream `acs-deployment` Community sample and applies practical Compose hardening patterns: fewer published ports, separated frontend/backend networks, health-gated startup, log rotation, resource limits, restart policies, and optional UI services via profiles.

The hardening follows Guillaume Lours [Docker Compose Tips](https://lours.me/posts/) series; each change in the companion [blog post](https://connect.hyland.com/t5/alfresco-blog/bg-p/alfresco1blog-board) cites the specific tip it comes from.

## Requirements

- Docker Engine or Docker Desktop with Docker Compose v2
- At least 12 GB of memory available for the stack

## Quick Start

Create your local environment file:

```bash
cp .env.example .env
```

Edit `.env` and replace every `CHANGE_ME_*` value.

Create the Postgres secret file. Its content must match `DB_PASSWORD` in `.env`:

```bash
mkdir -p secrets
printf '%s\n' 'your-db-password-from-.env' > secrets/db_password.txt
chmod 600 secrets/db_password.txt
```

Validate the rendered Compose model:

```bash
docker compose config
```

Start the headless stack:

```bash
docker compose up -d --wait
```

Start the stack with Share, Content App, and Control Center:

```bash
docker compose --profile ui up -d --wait
```

Open the local front door:

- Repository/API: http://localhost:8080/
- Share, when the `ui` profile is active: http://localhost:8080/share/
- Content App, when the `ui` profile is active: http://localhost:8080/content-app/
- Control Center, when the `ui` profile is active: http://localhost:8080/control-center/
- Traefik dashboard for local development: http://localhost:8888/dashboard/

## Production Overlay

Use the production overlay explicitly so the dev override is not merged:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d --wait
```

Before using this outside a local lab:

- Replace local passwords with managed secrets.
- Pin images by digest, not just tags.
- Disable or secure the Traefik insecure dashboard.
- Review `-Dcsrf.filter.enabled=false` before exposing the repository to users.
- Back up `pg-data`, `alf-data`, and `solr-data`.

## Files

- `compose.yaml`: base stack
- `compose.override.yaml`: local developer conveniences, automatically merged by `docker compose up`
- `compose.prod.yaml`: production-oriented overlay
- `commons/base.yaml`: reusable Traefik proxy and routing labels
- `.env.example`: committed template only
- `secrets/`: local file-backed secrets, intentionally committed without secret values
- `secrets/db_password.txt`: local Postgres secret file, intentionally ignored by Git

## Validation Commands

```bash
docker compose config
docker compose --profile ui config
docker compose -f compose.yaml -f compose.prod.yaml config
docker compose --profile ui ps
```

## License

This project is provided under the Apache License 2.0. Alfresco, Docker, Traefik, PostgreSQL, Solr, and ActiveMQ are separate projects with their own licenses.
