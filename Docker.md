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

# Copy the requirements.txt file to the working directory
COPY requirements.txt .

# Install the Python dependencies specified in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application code to the working directory
COPY . .

# Expose port 8000 to the host
EXPOSE 8000

# Command to run the Django development server
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000", "--settings=chat_connect.settings.settings_development"]
```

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

Docker Compose is used to define and run multi-container Docker applications. In this project, we use Docker Compose to manage the `redis` service and the `chat-app` service.

## Services

### Redis

The Redis service is used as an in-memory data structure store, primarily for caching and message brokering.

- **Service Name**: `my-redis`
- **Image**: `redis:7.2.4`
- **Ports**: Exposes port 6379 to the host
- **Volumes**: Mounts the custom `redis.conf` file to `/usr/local/etc/redis/redis.conf` inside the container
- **Command**: Starts Redis with the custom configuration file
- **Environment Variables**:
  - `REDIS_PASSWORD`: Password for securing Redis

### Chat App

The Chat App service runs the Django application.

- **Service Name**: `chat-app`
- **Build Context**: Current directory (.)
- **Ports**: Exposes port 8000 to the host
- **Depends On**: `myredis` service to ensure Redis starts first
- **Environment Variables**:
  - `REDIS_HOST`: Hostname for Redis (set to `my-redis`)
  - `REDIS_PORT`: Port for Redis (default: 6379)
  - `REDIS_PASSWORD`: Password for Redis

### Docker Compose File

Here is the full `docker-compose.yml` file:

```yaml
version: "2"
services:
  my-redis:
    image: redis:7.2.4
    ports:
      - "6379:6379"
    volumes:
      - ./redis.conf:/usr/local/etc/redis/redis.conf
    command: ["redis-server", "/usr/local/etc/redis/redis.conf"]
    environment:
      - REDIS_PASSWORD=${REDIS_PASSWORD}
  chat-app:
    build:
      context: .
    ports:
      - "8000:8000"
    depends_on:
      - myredis
    environment:
      - REDIS_HOST=my-redis
      - REDIS_PORT=${REDIS_PORT}
      - REDIS_PASSWORD=${REDIS_PASSWORD}
```

## Environment Variables

These environment variables should be defined in a `.env` file:
```
SECRET_KEY=<secret-key>
REDIS_PROTOCOL=<redis-protocol>
REDIS_HOST=<redis-host>
REDIS_PORT=<redis-port>
REDIS_PASSWORD=<your-secret-password>
REDIS_DB=1
ALLOWED_HOSTS=localhost,127.0.0.1
ENVIRON=<development/production>
```

## Running the application

```bash
docker-compose up --no-cache
```

## Build only one service

```bash
docker-compose build <service_name>
docker-compose build chat-app
```

## Rebuild All Services and Force Recreate Containers:

```bash
docker-compose up --build --force-recreate
```