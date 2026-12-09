
# 10 — Docker Compose

## Overview

Docker Compose is a tool used to define and manage multi-container Docker applications.

It allows us to configure multiple services in a single YAML file and manage them together.

Example application:

```text id="x3y9z1"
             Docker Compose
                   |
       -------------------------
       |                       |
   Web Service            Database Service
       |                       |
     Nginx                   MySQL
```

Docker Compose is commonly used for:

- Local development environments
- Multi-container applications
- Testing environments
- Application deployment
- Managing container networks and volumes

---

## 1. What is Docker Compose?

Docker Compose allows us to define an application's services in a file such as:

```text id="3n5g0p"
compose.yaml
```

The file contains configuration for:

- Services
- Images
- Build instructions
- Ports
- Networks
- Volumes
- Environment variables
- Dependencies

Modern Docker installations use the Compose plugin with the command:

```bash id="x3h4n9"
docker compose
```

Older installations may use the standalone command:

```bash id="7v9z2b"
docker-compose
```

Prefer the modern `docker compose` command.

---

## 2. Basic Compose File

Example `compose.yaml`:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

Explanation:

- `services` defines the application's containers.
- `web` is the service name.
- `image` specifies the Docker image.
- `ports` publishes the container port to the host.

Start the application:

```bash id="8y2k4v"
docker compose up
```

Open:

```text id="6f1z8a"
http://localhost:8080
```

Stop the application:

```bash id="7n4m1q"
docker compose down
```

---

## 3. Important Docker Compose Commands

### Start services

```bash id="q1w2e3"
docker compose up
```

Start in detached mode:

```bash id="a4s5d6"
docker compose up -d
```

### Stop services

```bash id="f7g8h9"
docker compose stop
```

### Stop and remove containers and networks

```bash id="j1k2l3"
docker compose down
```

### List services

```bash id="m4n5o6"
docker compose ps
```

### View logs

```bash id="p7q8r9"
docker compose logs
```

Follow logs:

```bash id="s1t2u3"
docker compose logs -f
```

View logs for a specific service:

```bash id="v4w5x6"
docker compose logs web
```

### Restart services

```bash id="y7z8a9"
docker compose restart
```

### Pull images

```bash id="b1c2d3"
docker compose pull
```

### Remove services

```bash id="e4f5g6"
docker compose down
```

Remove containers, networks, and Compose-managed anonymous volumes:

```bash id="h7i8j9"
docker compose down -v
```

Be careful: `-v` removes associated volumes, including named volumes declared in the Compose file. This can delete persistent application data.

---

## 4. Multiple Services

Example:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"

  redis:
    image: redis:alpine
```

Start both services:

```bash id="k1l2m3"
docker compose up -d
```

Check running services:

```bash id="n4o5p6"
docker compose ps
```

Compose creates a default network for the application.

Services can communicate using their service names.

For example, the `web` service can reach Redis using:

```text id="q7r8s9"
redis:6379
```

---

## 5. Build an Image Using Docker Compose

Compose can build an image from a Dockerfile.

Example:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: myapp:v1
```

Build the image:

```bash id="t1u2v3"
docker compose build
```

Build and start the services:

```bash id="w4x5y6"
docker compose up -d --build
```

Here:

- `context` specifies the build context.
- `dockerfile` specifies the Dockerfile name.
- `image` assigns the resulting image name.

---

## 6. Port Mapping

Compose uses the same port mapping format as Docker.

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

The format is:

```text id="z7a8b9"
HOST_PORT:CONTAINER_PORT
```

Access the application:

```text id="c1d2e3"
http://localhost:8080
```

---

## 7. Volumes in Docker Compose

Volumes allow data to persist independently of containers.

Example:

```yaml
services:
  database:
    image: mysql:8
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

Compose creates the named volume if it does not already exist.

The volume can persist even after the container is removed.

---

## 8. Networks in Docker Compose

Compose creates a default network for the application unless configured otherwise.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine
    networks:
      - app-network

  backend:
    image: redis:alpine
    networks:
      - app-network

networks:
  app-network:
```

Both services can communicate over `app-network`.

The frontend can access Redis using:

```text id="f4g5h6"
backend:6379
```

Service-name DNS resolution is available on the Compose network.

---

## 9. depends_on

`depends_on` specifies service startup order.

Example:

```yaml
services:
  app:
    image: nginx:alpine
    depends_on:
      - redis

  redis:
    image: redis:alpine
```

Compose starts Redis before starting the app service.

Important: Basic `depends_on` does not guarantee that Redis is ready to accept connections. It only controls startup order.

For readiness-based startup, configure a health check and use a supported `condition: service_healthy` dependency.

---

## 10. Example — Web and Redis

Directory structure:

```text id="i7j8k9"
basic-app/
└── compose.yaml
```

Create `compose.yaml`:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    depends_on:
      - redis

  redis:
    image: redis:alpine
```

Start the application:

```bash id="l1m2n3"
docker compose up -d
```

Check containers:

```bash id="o4p5q6"
docker compose ps
```

Check logs:

```bash id="r7s8t9"
docker compose logs
```

Open:

```text id="u1v2w3"
http://localhost:8080
```

Stop the application:

```bash id="x4y5z6"
docker compose down
```

---

## 11. Compose File Name

Compose automatically looks for standard filenames such as:

```text id="a7b8c9"
compose.yaml
compose.yml
docker-compose.yaml
docker-compose.yml
```

You can also specify a file explicitly:

```bash id="d1e2f3"
docker compose -f compose.dev.yaml up -d
```

This is useful when maintaining separate configurations for development and production.

---

## 12. Common Docker Compose Errors

### Error: no configuration file provided

Make sure you are in the directory containing the Compose file.

Check:

```bash id="g4h5i6"
ls
```

Or specify the file:

```bash id="j7k8l9"
docker compose -f compose.yaml up -d
```

### Error: port is already allocated

Another service is using the host port.

Change:

```yaml
ports:
  - "8081:80"
```

### Error: service cannot connect to another service

Check:

- Both services are running.
- They share a network.
- The correct service name is used.
- The target application is listening on the expected port.
- The application is ready to accept connections.

### Error: container exits immediately

Check the logs:

```bash id="m1n2o3"
docker compose logs SERVICE_NAME
```

---

## 13. Interview Questions

### Q1. What is Docker Compose?

A tool used to define and manage multi-container Docker applications using a YAML file.

### Q2. What is the purpose of `compose.yaml`?

It defines the application's services, networks, volumes, and other configuration.

### Q3. What is the difference between `docker run` and `docker compose up`?

`docker run` starts an individual container. `docker compose up` manages the services defined in a Compose application.

### Q4. What is `docker compose up -d`?

It starts the Compose application in detached mode.

### Q5. What is `docker compose down`?

It stops and removes the Compose application's containers and networks.

### Q6. What is `depends_on`?

It defines service startup order. Basic `depends_on` does not guarantee application readiness.

### Q7. How do services communicate in Compose?

Services on the same Compose network can communicate using their service names.

### Q8. How do you build an image using Compose?

```bash
docker compose build
```

### Q9. How do you view Compose logs?

```bash
docker compose logs
```

### Q10. What happens when you run `docker compose down -v`?

It removes the containers, networks, and associated declared named volumes and anonymous volumes. Use it carefully because volume data may be deleted.

---

## Summary

- Docker Compose manages multi-container applications.
- `compose.yaml` defines services and their configuration.
- `docker compose up -d` starts services in the background.
- `docker compose down` stops and removes containers and networks.
- Compose provides service-name communication through its network.
- Volumes can be configured for persistent data.
- `depends_on` controls startup order but does not automatically guarantee readiness.
- Compose can build images using Dockerfiles.

## Next Module

[11 — Environment Variables](../11-environment-variables/)
