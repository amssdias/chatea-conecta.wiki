# Chatea Conecta - Installation Guide

## Overview

**Chatea Conecta** is a real-time chat application built with **Django Channels** where users can enter a chat room and talk to strangers from around the world.

## Tech Stack

- Django
- Django Channels
- WebSockets
- Daphne
- Redis
- MySQL
- Celery
- Docker
- Docker Compose

## Prerequisites

To run the project locally, make sure you have installed:

- Docker
- Docker Compose

The project should be run with Docker to simplify setup and service orchestration.

## Project Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd <project-folder>
```

### 2. Create the environment variables file

Before running the project, configure the required environment variables.

Example:

```env
SECRET_KEY=<secret-key>
DB_NAME=chat-app-db
DB_HOST=db
DB_PORT=3306
REDIS_PROTOCOL=redis
REDIS_PORT=6379
REDIS_PASSWORD=<redis-password>
ALLOWED_HOSTS=localhost,127.0.0.1,chat-app
ENVIRON=production
DJANGO_REDIS_CACHE_DB=0
REDIS_DB_CHANNEL=1
REDIS_DB_CELERY=2
MYSQL_USER=<mysql-user>
MYSQL_PASSWORD=<mysql-password>
MYSQL_ROOT_PASSWORD=<mysql-root-password>
SENTRY_DNS=<sentry_dns>
CSRF_TRUSTED_ORIGINS=http://localhost,http://127.0.0.1
AWS_ACCESS_KEY_ID=<AWS_ACCESS_KEY_ID>
AWS_SECRET_ACCESS_KEY=<AWS_SECRET_ACCESS_KEY>
AWS_DEFAULT_REGION=<AWS_DEFAULT_REGION>
```

#### Notes about environment variables

- `SENTRY_DNS` is optional. It is only used for logging.
- AWS credentials are also optional for local development, since they are only used for some Django commands.
- Redis and MySQL credentials must be configured correctly before starting the project.

### Redis Configuration

Before running the project, create a redis.conf file with the Redis port and password configuration.

Example:

```
port 6379
requirepass <redis-password>
```

Make sure the password matches the value defined in:

```env
REDIS_PASSWORD=<redis-password>
```

### Running the Project

The project can be started using the development Docker Compose file:
```bash
docker compose -f docker-compose.dev.yml up --build
```

### Additional Notes
- The application uses Daphne as the ASGI server.
- Redis is used for Channels and Celery.
- MySQL is used as the main database.
- Celery is included as part of the project services.
- The development environment is intended to be run fully through Docker.

