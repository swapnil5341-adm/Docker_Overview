
# 05 — Dockerfile

## Overview

A Dockerfile is a text file that contains instructions for building a Docker image.

Instead of manually configuring a container every time, we define the required configuration in a Dockerfile and build an image from it.

Example workflow:

```text
Dockerfile → Docker Image → Docker Container
```

A Dockerfile helps us:

- Automate image creation
- Maintain consistent application environments
- Share application configuration
- Rebuild images whenever application changes are made

---

## 1. Dockerfile Syntax

A Dockerfile contains instructions written in a specific format.

```dockerfile
INSTRUCTION argument
```

Example:

```dockerfile
FROM nginx:alpine

WORKDIR /usr/share/nginx/html

COPY index.html .

EXPOSE 80
```

Each instruction performs a specific task during image building or defines the resulting image configuration.

---

## 2. Important Dockerfile Instructions

### FROM

Specifies the base image.

```dockerfile
FROM ubuntu:24.04
```

Example:

```dockerfile
FROM nginx:alpine
```

Every regular Dockerfile begins with a `FROM` instruction, unless using special syntax such as a build-only stage.

### WORKDIR

Sets the working directory inside the image.

```dockerfile
WORKDIR /app
```

If the directory does not exist, Docker creates it.

Instructions such as `RUN`, `COPY`, and `CMD` use this working directory where applicable.

### COPY

Copies files or directories from the build context into the image.

```dockerfile
COPY index.html /app/
```

Example:

```dockerfile
WORKDIR /app

COPY package.json .
```

`COPY` is generally preferred for copying application files.

### ADD

Copies files into the image, with additional features such as automatically extracting local tar archives.

```dockerfile
ADD application.tar.gz /app/
```

For ordinary file copying, prefer `COPY` because its behavior is simpler and more explicit.

### RUN

Executes a command during image building.

```dockerfile
RUN apt-get update
```

Example:

```dockerfile
RUN apt-get update && apt-get install -y curl
```

The command runs while the image is being built, not when the container starts.

### ENV

Defines environment variables that are available in the resulting image and containers created from it.

```dockerfile
ENV APP_ENV=production
```

Example:

```dockerfile
ENV PORT=3000
```

Environment variables can be accessed by applications running inside the container.

Do not store passwords, API keys, or other secrets in `ENV`.

### ARG

Defines a build-time variable.

```dockerfile
ARG APP_VERSION=1.0
```

Use it during the build:

```dockerfile
ARG APP_VERSION=1.0

RUN echo "Building version ${APP_VERSION}"
```

Pass a value during build:

```bash
docker build --build-arg APP_VERSION=2.0 -t myapp:v2 .
```

`ARG` is primarily intended for build-time configuration. It is not a secure place for secrets.

### EXPOSE

Documents the port that the application is expected to listen on.

```dockerfile
EXPOSE 80
```

Important: `EXPOSE` does not publish the port to the host.

To publish a port, use `-p` when running the container:

```bash
docker run -d -p 8080:80 nginx
```

### USER

Specifies the user that runs subsequent instructions and the application by default.

```dockerfile
USER appuser
```

For security, applications should generally run as a non-root user when possible.

### CMD

Specifies the default command or arguments to run when a container starts.

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

A Dockerfile can have only one effective `CMD` instruction; if multiple are present, the last one takes effect.

### ENTRYPOINT

Defines the main executable for the container.

```dockerfile
ENTRYPOINT ["nginx"]
```

It is commonly used when the container is intended to run a particular application or command.

### VOLUME

Declares a mount point intended for persistent or externally managed data.

```dockerfile
VOLUME ["/data"]
```

Docker can mount storage at this location when a container is created.

For persistent application data, named volumes are commonly used.

### LABEL

Adds metadata to an image.

```dockerfile
LABEL maintainer="admin@example.com"
```

Example:

```dockerfile
LABEL version="1.0"
LABEL description="My web application"
```

### HEALTHCHECK

Defines a command Docker can use to check whether a container is healthy.

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s \
  CMD curl -f http://localhost/ || exit 1
```

A health check can report the container as healthy or unhealthy.

### SHELL

Changes the default shell used by shell-form instructions such as `RUN`.

Example:

```dockerfile
SHELL ["/bin/bash", "-c"]
```

This is useful when a specific shell is required.

---

## 3. CMD vs ENTRYPOINT

Both instructions define what happens when a container starts, but they serve different purposes.

### CMD

Provides the default command or arguments.

```dockerfile
CMD ["sleep", "300"]
```

Run:

```bash
docker run myimage
```

The container runs:

```bash
sleep 300
```

You can override the command:

```bash
docker run myimage sleep 600
```

### ENTRYPOINT

Defines the main executable.

```dockerfile
ENTRYPOINT ["sleep"]
CMD ["300"]
```

Run:

```bash
docker run myimage
```

The container runs:

```bash
sleep 300
```

Override the default argument:

```bash
docker run myimage 600
```

The container runs:

```bash
sleep 600
```

### Common Difference

| CMD | ENTRYPOINT |
|---|---|
| Provides default command or arguments | Defines the main executable |
| Easily overridden by command arguments | Usually remains the executable |
| Commonly used for default behavior | Commonly used for fixed application behavior |

Prefer the exec form using JSON array syntax:

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

---

## 4. RUN vs CMD

| RUN | CMD |
|---|---|
| Executes during image build | Executes when container starts |
| Creates image layers | Defines default container command |
| Used to install packages or configure files | Used to start the application |

Example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl

CMD ["bash"]
```

Here:

- `RUN` installs curl while building the image.
- `CMD` starts bash when the container runs.

---

## 5. Build Context

The build context is the set of files Docker can access during a build.

Example:

```bash
docker build -t myapp .
```

The dot (`.`) means the current directory is the build context.

Docker can copy files from the build context:

```dockerfile
COPY index.html /app/
```

However, Docker cannot copy files from outside the build context using ordinary `COPY` instructions.

---

## 6. .dockerignore

A `.dockerignore` file excludes files and directories from the build context.

Example:

```text
node_modules
.git
.env
*.log
```

Benefits:

- Reduces build context size
- Speeds up builds
- Prevents unnecessary files from being copied
- Helps avoid accidentally including sensitive files

Create it in the same directory as the Dockerfile.

Do not include secrets in the build context unless they are handled through an appropriate secure build mechanism.

---

## 7. Practical Example — Nginx Web Server

Create a project directory:

```bash
mkdir dockerfile-demo
cd dockerfile-demo
```

Create a file named `Dockerfile`:

```dockerfile
FROM nginx:alpine

LABEL app="dockerfile-demo"

WORKDIR /usr/share/nginx/html

COPY index.html .

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Create `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Dockerfile Demo</title>
</head>
<body>
    <h1>Hello from Dockerfile!</h1>
</body>
</html>
```

Build the image:

```bash
docker build -t dockerfile-demo:v1 .
```

Run the container:

```bash
docker run -d \
  --name dockerfile-container \
  -p 8080:80 \
  dockerfile-demo:v1
```

Open in browser:

```text
http://localhost:8080
```

Check the container:

```bash
docker ps
```

View logs:

```bash
docker logs dockerfile-container
```

Stop the container:

```bash
docker stop dockerfile-container
```

Remove the container:

```bash
docker rm dockerfile-container
```

---

## 8. Common Dockerfile Best Practices

1. Use a small and trusted base image when appropriate.
2. Prefer `COPY` over `ADD` for ordinary file copying.
3. Use `.dockerignore` to exclude unnecessary files.
4. Combine related commands where it improves image efficiency.
5. Remove package-manager caches when appropriate.
6. Avoid running applications as root when possible.
7. Do not store secrets in Dockerfile instructions.
8. Use explicit image versions instead of relying blindly on `latest`.
9. Prefer exec-form `CMD` and `ENTRYPOINT`.
10. Keep Dockerfiles simple and readable.

---

## 9. Interview Questions

### Q1. What is a Dockerfile?

A text file containing instructions to build a Docker image.

### Q2. What is the purpose of `FROM`?

It specifies the base image used for the build.

### Q3. What is the difference between `COPY` and `ADD`?

`COPY` copies files and directories. `ADD` also supports features such as extracting local tar archives. Use `COPY` for normal file copying.

### Q4. What is the difference between `RUN` and `CMD`?

`RUN` executes during image building. `CMD` defines the default command when a container starts.

### Q5. What is the difference between `CMD` and `ENTRYPOINT`?

`CMD` provides a default command or arguments. `ENTRYPOINT` defines the main executable.

### Q6. What is `WORKDIR`?

It sets the working directory for subsequent Dockerfile instructions.

### Q7. Does `EXPOSE` publish a port?

No. It documents the intended container port. Port publishing is done using `docker run -p`.

### Q8. What is `.dockerignore`?

A file used to exclude unnecessary files from the Docker build context.

### Q9. What is `ARG`?

A variable used primarily during image building.

### Q10. What is `ENV`?

An environment variable configured in the image and available to containers created from it.

### Q11. What is the purpose of `USER`?

It specifies the user under which subsequent instructions and the application run by default.

### Q12. What is a Docker build context?

The set of files and directories made available to Docker during the build.

---

## Summary

- A Dockerfile defines how to build a Docker image.
- `FROM` specifies the base image.
- `RUN` executes commands during image building.
- `COPY` copies files from the build context.
- `CMD` defines the default container command.
- `ENTRYPOINT` defines the main executable.
- `ENV` and `ARG` are used for configuration.
- `EXPOSE` documents a port but does not publish it.
- `.dockerignore` excludes unnecessary files from the build context.

## Next Module

[06 — Docker Build and Tag](../06-docker-build-and-tag/)
