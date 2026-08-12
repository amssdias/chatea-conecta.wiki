# Docker Compose Setup

## Overview

The Docker configuration is split into three files:

- **`docker-compose.yml`** — shared configuration used by every environment. Defines Redis, MySQL, Django, Celery, Celery Beat, healthchecks, networking and the database volume.
- **`docker-compose.dev.yml`** — development-specific configuration. Exposes ports, uses the development Dockerfile, mounts the source code and loads development environment variables.
- **`docker-compose.prod.yml`** — production-specific configuration. Uses the production Dockerfile, production environment variables, restart policies and does not expose Redis or MySQL publicly.

The base file must always be combined with either the development or production file.

```text
docker-compose.yml + docker-compose.dev.yml
docker-compose.yml + docker-compose.prod.yml
```

Docker Compose merges the files from left to right.

---

## Environment Variables

Environment variables are separated by environment and service:

```text
.envs/
├── development/
│   ├── redis.env
│   ├── mysql.env
│   ├── django.env
│   └── docker.env
└── production/
    ├── redis.env
    ├── mysql.env
    ├── django.env
    └── docker.env
```

Before starting the application, these files must be configured with the required credentials and application settings.

`env_file` loads the variables from the specified file into that service's container.

For example:

```yaml
env_file:
  - .envs/development/django.env
  - .envs/development/docker.env
```

Sensitive environment files should **not be committed to Git**.

---

## Development

Start the development environment:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up
```

Build/rebuild the images before starting:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

Run in the background:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

Stop the environment:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml down
```

View logs:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml logs -f
```

Development exposes:

```text
Django → localhost:8000
MySQL  → localhost:3306
Redis  → localhost:6379
```

The project directory is mounted into the Django and Celery containers, so normal source-code changes do not require rebuilding the image.

### Run Django locally

Redis and MySQL can also be started independently:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d my-redis db
```

This is useful when running Django directly from PyCharm while keeping Redis and MySQL inside Docker.

---

## Production

Start production:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up --build -d
```

Rebuild and recreate the containers:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up --build -d --force-recreate
```

Stop production:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml down
```

View logs:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml logs -f
```

In production:

- Redis and MySQL are only available inside the Docker network.
- Django is bound to `127.0.0.1:8000`.
- Services use `restart: unless-stopped`.
- Source code is built into the image instead of being bind-mounted.
- Production static files are persisted through `./prod_static`.

---

## Healthchecks and Startup Order

Redis and MySQL define healthchecks in `docker-compose.yml`.

Django and Celery wait for both services to become healthy before starting:

```text
Redis ──┐
        ├── healthy → Django / Celery
MySQL ──┘
```

This prevents the application from trying to connect while Redis or MySQL are still initializing.

---

## Useful Commands

Build one service:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml build chat-app
```

Run Django migrations:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml exec chat-app python manage.py migrate
```

Open a Django shell:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml exec chat-app python manage.py shell
```

Check running containers:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml ps
```

> **Note:** MySQL data is stored in the `db_data` Docker volume. Normal `docker compose down` keeps the data. Using `docker compose down -v` also deletes the volume and therefore the local database data.