
# 06 — Docker Build and Tag

## Overview

A Dockerfile contains instructions to create a Docker image.

The `docker build` command reads the Dockerfile and builds an image.

Docker tags are used to identify different versions of an image.

For example:

```text
myapp:v1
myapp:v2
myapp:latest
```

---

## 1. Docker Build

### Basic build command

Run this command from the directory containing your Dockerfile:

```bash
docker build .
```

Here:

- `docker build` builds an image.
- `.` specifies the build context (the current directory).

### Build with an image name

```bash
docker build -t myapp .
```

The `-t` option assigns a name to the image.

### Build with a version tag

```bash
docker build -t myapp:v1 .
```

Image name:

```text
myapp:v1
```

---

## 2. Understanding Image Tags

A tag is a label used to identify a particular image version.

Syntax:

```text
IMAGE_NAME:TAG
```

Example:

```text
nginx:1.27
```

Here:

- `nginx` is the image name.
- `1.27` is the tag.

Common examples:

```text
myapp:v1
myapp:v2
myapp:production
myapp:development
myapp:latest
```

If no tag is specified, Docker generally uses `latest` as the default tag.

For example:

```bash
docker build -t myapp .
```

is equivalent to:

```bash
docker build -t myapp:latest .
```

Important: `latest` does not automatically mean the newest image. It is simply a tag name.

---

## 3. Build an Image from a Dockerfile

Create a project directory:

```bash
mkdir docker-build-demo
cd docker-build-demo
```

Create a Dockerfile:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Create `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker Build Demo</title>
</head>
<body>
    <h1>Hello from my Docker image!</h1>
</body>
</html>
```

Build the image:

```bash
docker build -t mynginx:v1 .
```

Verify the image:

```bash
docker images
```

Run a container:

```bash
docker run -d --name nginx-demo -p 8080:80 mynginx:v1
```

Open in browser:

```text
http://localhost:8080
```

---

## 4. Tag an Existing Image

You can add another tag to an existing image without rebuilding it.

Syntax:

```bash
docker tag SOURCE_IMAGE TARGET_IMAGE
```

Example:

```bash
docker tag mynginx:v1 mynginx:v2
```

Verify:

```bash
docker images
```

You may see:

```text
REPOSITORY   TAG   IMAGE ID
mynginx      v1    abc123
mynginx      v2    abc123
```

Both tags point to the same image ID.

A tag does not create a separate copy of the image's layers.

---

## 5. Build Multiple Versions

Build version 1:

```bash
docker build -t myapp:v1 .
```

Make changes to the application or Dockerfile.

Build version 2:

```bash
docker build -t myapp:v2 .
```

List images:

```bash
docker images
```

You can keep multiple versions for testing or rollback.

---

## 6. Build Without Using the Cache

Docker uses cached build layers to speed up image builds.

To build without using the cache:

```bash
docker build --no-cache -t myapp:v2 .
```

This forces Docker to execute the build instructions again rather than reusing cached layers.

Use this when you need a fresh build, but remember that external dependencies may still need explicit version pinning for reproducibility.

---

## 7. Specify a Different Dockerfile

By default, Docker looks for a file named `Dockerfile`.

To use a different filename:

```bash
docker build -f Dockerfile.dev -t myapp:dev .
```

Another example:

```bash
docker build -f Dockerfile.prod -t myapp:prod .
```

---

## 8. Build from a Specific Directory

Example directory structure:

```text
myproject/
├── Dockerfile
├── app/
│   └── index.html
└── config/
```

Build from the project directory:

```bash
cd myproject
docker build -t myproject:v1 .
```

The final `.` is the build context.

Docker can access files inside the build context when processing instructions such as `COPY`.

---

## 9. Remove an Image

List images:

```bash
docker images
```

Remove an image by name and tag:

```bash
docker rmi mynginx:v1
```

Remove an image by ID:

```bash
docker rmi IMAGE_ID
```

If a container is using the image, you may need to stop and remove that container first.

---

## 10. Common Docker Build Errors

### Error: Dockerfile not found

Check the current directory:

```bash
pwd
ls -la
```

Make sure the Dockerfile exists.

### Error: COPY failed

Check that the file exists inside the build context.

Example:

```dockerfile
COPY index.html /usr/share/nginx/html/
```

The source file `index.html` must be available in the build context and not excluded by `.dockerignore`.

### Error: Permission denied

Check file permissions and whether Docker has permission to access the build context.

### Error: No space left on device

Check Docker disk usage:

```bash
docker system df
```

Remove unused resources carefully:

```bash
docker image prune
```

---

## 11. Interview Questions

### Q1. What is `docker build`?

It is a command used to build a Docker image from a Dockerfile and a build context.

### Q2. What is a Docker tag?

A tag is a label used to identify an image version, such as `myapp:v1`.

### Q3. What is the purpose of `-t`?

The `-t` option assigns a name and optionally a tag to the image.

### Q4. What does the dot (`.`) mean in `docker build -t myapp .`?

It specifies the current directory as the build context.

### Q5. Does changing a tag create a new image?

No. Tagging an existing image creates another reference to the same image.

### Q6. What is the `latest` tag?

It is a conventional tag name. It does not guarantee that the image is the newest version.

### Q7. What is Docker build cache?

Docker reuses previously built layers when the relevant build instructions and inputs have not changed.

### Q8. How do you build without cache?

```bash
docker build --no-cache -t myapp:v1 .
```

### Q9. How do you use a custom Dockerfile name?

```bash
docker build -f Dockerfile.dev -t myapp:dev .
```

### Q10. How do you add a new tag to an existing image?

```bash
docker tag myapp:v1 myapp:v2
```

### Q11. What is the difference between an image and a tag?

An image contains the filesystem layers and configuration. A tag is a human-readable reference to an image.

### Q12. Does `docker build` start a container?

No. It creates an image. A container is started separately using `docker run` or another container-management command.

---

## Summary

- `docker build` creates an image from a Dockerfile.
- `-t` assigns an image name and tag.
- The build context determines which files Docker can access.
- Tags help manage image versions.
- `docker tag` adds a reference to an existing image.
- `--no-cache` disables reuse of build cache.
- `-f` specifies a custom Dockerfile.
- `latest` is a tag name, not a guarantee of the newest image.

## Next Module

[07 — Docker Hub and Registry](../07-docker-hub-and-registry/)
