# Dockerfile Setup

## Overview

A Dockerfile is a script that contains a series of instructions on how to build a Docker image. In this project, the Dockerfile is used to set up the environment for running a Django application.

### Dockerfile Breakdown

Below is the Dockerfile with explanations for each instruction.

```dockerfile
# Use the official Python 3.9 image from the Docker Hub
FROM python:3.9

# Set the working directory inside the container to /usr/src/app
WORKDIR /usr/src/app

RUN pip install pipenv

# Copy the Pipfile and Pipfile.lock
COPY Pipfile Pipfile.lock ./

# Install all packages (including development packages) system-wide
RUN pipenv install --dev --system

# Copy the rest of the application code to the working directory
COPY . .

# Expose port 8000 to the host
EXPOSE 8000

# Command to run the Django development server
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000", "--settings=chat_connect.settings.settings_development"]
```

### Explanation
1. Install pipenv: Install pipenv using ```pip install pipenv```.
2. Copy Pipfile and Pipfile.lock: Copy Pipfile and Pipfile.lock to the Docker container.
3. Install All Packages System-wide:
  - Use ```pipenv install --dev --system --deploy``` to install all packages, including development packages, system-wide (without creating a virtual environment).
  - The ```--system``` flag tells pipenv to install the packages globally rather than in a virtual environment.
  - The ```--deploy``` flag ensures that the exact versions specified in Pipfile.lock are used, and the build will fail if Pipfile.lock is out of date or missing. As well it avoids install dev dependacies
4. Copy Application Code: Copy the rest of your application code to the Docker container.
5. Set Environment Variables for Development: Set the necessary environment variables for the **development** and **production** environment.
6. Expose Port: Expose port 8000 for the application.
7. Run Development Server: Use the default Python environment to run Django's development server.


## Building the docker image

To build the Docker image for the chat application, use the following command:
```bash
docker build -t chat-app .
```

## Running the Docker Image

To run the Docker container, use:
```bash
docker run -p 8000:8000 --env-file .env chat-app
```


# Docker Compose Setup

## Overview

Docker Compose is used to define and run multi-container Docker applications. In this project, Docker Compose manages multiple services, including `redi`s, `mysql`, `chat-app`, and worker services like `celery` and `celery-beat`.

## Services

### Redis

The Redis service is used as an in-memory data structure store, primarily for caching and message brokering.

- **Service Name**: `my-redis`
- **Image**: `redis:7.2.4`
- **Container Name**: `redis`
- **Ports**: Exposes port 6379 to the host
- **Volumes**: Mounts the custom `redis.conf` file to `/usr/local/etc/redis/redis.conf` inside the container
- **Command**: Starts Redis with the custom configuration file

### MySQL Database

This service runs a MySQL database to store data for the Chat App.

- **Service Name**: `db`
- **Image**: `mysql`
- **Container Name**: `mysql-db`
- **Ports**: Exposes port 3306 to the host
- **Volumes**:
  - `db_data` mounted at `/var/lib/mysql` for data persistence
- **Environment Variables:**
  - `MYSQL_DATABASE`: Name of the database for the Chat App (set to `chat-app-db`)
  - `MYSQL_USER`: MySQL username (from `.env`)
  - `MYSQL_PASSWORD`: MySQL user password (from `.env`)
  - `MYSQL_ROOT_PASSWORD`: Root password for MySQL (from `.env`)

### Chat App

The Chat App service runs the Django application. It relies on both Redis for caching and MySQL for data storage.

- **Service Name**: `chat-app`
- **Container Name**: `chat-app`
- **Build Context**: Current directory (.)
- **Ports**: Exposes port 8000 to the host
- **Dockerfile**: Uses a Dockerfile from the `deployments/${ENVIRON}/Dockerfile` path
- **Depends On**: Depends on both `my-redis` and `db` to ensure they start before the chat app
- **Environment Variables**:
  - `SECRET_KEY`:Django's secret key (from `.env`)
  - `DB_NAME`: Name of the database (set to `chat-app-db`)
  - `DB_USER`: MySQL username (from `.env`)
  - `DB_PASSWORD`: MySQL password (from `.env`)
  - `DB_HOST`: Hostname for the database (set to `db`)
  - `DB_PORT`: Port for the database (set to `3306`)
  - Redis environment variables to configure caching:
    - `REDIS_PROTOCOL`, `REDIS_PASSWORD`, `REDIS_HOST`, `REDIS_PORT`, `DJANGO_REDIS_CACHE_DB`

### Celery Worker

The Celery Worker service runs background tasks for the chat application, using Redis as a message broker.

- **Service Name**: `celery`
- **Container Name**: `celery-worker`
- **Build Context**: Current directory (`.`)
- **Dockerfile**: Uses the same Dockerfile as `chat-app` from the `deployments/${ENVIRON}/Dockerfile` path
- **Depends On:**:
  - `my-redis`: Ensures Redis starts first
  - `chat-app`: Ensures the Chat App service is running
- **Volumes**: Mounts the project directory to `/usr/src/app` inside the container
- **Environment Variables**: Similar to `chat-app`, with Redis and database configurations
- Command: Runs the Celery worker with 4 concurrent processes:
```shell
celery -A chat_connect worker --loglevel=info --concurrency=4
```


### Docker Compose File

Here is the full `docker-compose.yml` file:

```yaml
version: "2"
services:
  my-redis:
    image: redis:7.2.4
    container_name: redis
    ports:
      - "6379:6379"
    volumes:
      - ./redis.conf:/usr/local/etc/redis/redis.conf
    command: ["redis-server", "/usr/local/etc/redis/redis.conf"]

  db:
    image: mysql
    container_name: mysql-db
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql
    environment:
      - MYSQL_DATABASE=chat-app-db
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}

  chat-app:
    container_name: chat-app
    build:
      context: .
      dockerfile: deployments/${ENVIRON}/Dockerfile
    ports:
      - "8000:8000"
    volumes:
      - .:/usr/src/app
    depends_on:
      - my-redis
      - db
    environment:
      - SECRET_KEY=${SECRET_KEY}
      - DB_NAME=chat-app-db
      - DB_USER=${MYSQL_USER}
      - DB_PASSWORD=${MYSQL_PASSWORD}
      - DB_HOST=db
      - DB_PORT=3306
      - REDIS_PROTOCOL=${REDIS_PROTOCOL}
      - REDIS_PASSWORD=${REDIS_PASSWORD}
      - REDIS_HOST=my-redis
      - REDIS_PORT=6379
      - DJANGO_REDIS_CACHE_DB=${DJANGO_REDIS_CACHE_DB}
      - REDIS_DB_CHANNEL=${REDIS_DB_CHANNEL}
      - REDIS_DB_CELERY=${REDIS_DB_CELERY}

  celery:
    container_name: celery-worker
    build:
      context: .
      dockerfile: deployments/${ENVIRON}/Dockerfile
    depends_on:
      - my-redis
      - chat-app
    volumes:
      - .:/usr/src/app
    environment: *shared_env
    command: ["celery", "-A", "chat_connect", "worker", "--loglevel=info", "--concurrency=4"]

  celery-beat:
    container_name: celery-beat
    build:
      context: .
      dockerfile: deployments/${ENVIRON}/Dockerfile
    depends_on:
      - my-redis
      - chat-app
      - celery
    volumes:
      - .:/usr/src/app
    environment: *shared_env
    command: ["celery", "-A", "chat_connect", "beat", "--loglevel=info", "--scheduler=django_celery_beat.schedulers.DatabaseScheduler"]

volumes:
  db_data:

```

## Environment Variables

These environment variables should be defined in a `.env` file:
```makefile
SECRET_KEY=<secret-key>
MYSQL_USER=<mysql-username>
MYSQL_PASSWORD=<mysql-password>
MYSQL_ROOT_PASSWORD=<mysql-root-password>
REDIS_PROTOCOL=<redis-protocol>
REDIS_PASSWORD=<redis-password>
DJANGO_REDIS_CACHE_DB=<redis-cache-db-index>
REDIS_DB_CHANNEL=<redis-channel-db-index>
REDIS_DB_CELERY=<redis-celery-db-index>
ENVIRON=<development/production>
CSRF_TRUSTED_ORIGINS=<trusted,origins>
AWS_ACCESS_KEY_ID=<aws-access-key-id>
AWS_SECRET_ACCESS_KEY=<aws-secret-access-key>
```

## Running the application

To start all services:

```bash
docker-compose -f docker-compose.dev.yml up --no-cache
```

## Build only one service

```bash
docker-compose build <service_name>
docker-compose build chat-app
```

## Rebuild All Services and Force Recreate Containers:

```bash
docker-compose -f docker-compose.prod.yml up --build -d --force-recreate
```