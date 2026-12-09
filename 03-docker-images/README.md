
# 03 - Docker Images

## Table of Contents

- [Introduction](#introduction)
- [What Is a Docker Image?](#what-is-a-docker-image)
- [Image vs Container](#image-vs-container)
- [Docker Image Commands](#docker-image-commands)
- [Pull Images](#pull-images)
- [Inspect Images](#inspect-images)
- [Image Tags](#image-tags)
- [Image Layers](#image-layers)
- [Image History](#image-history)
- [Remove Images](#remove-images)
- [Save and Load Images](#save-and-load-images)
- [Practical Example](#practical-example)
- [Common Issues](#common-issues)
- [Interview Questions](#interview-questions)

---

## Introduction

A Docker image is a packaged template used to create Docker containers.

Images contain the application, its dependencies, libraries,
configuration, and filesystem required to run the application.

Docker images are commonly downloaded from registries such as
Docker Hub or built using a Dockerfile.

In this module, we will learn how to manage Docker images
using Docker CLI commands.

---

## What Is a Docker Image?

A Docker image is a read-only template used to create containers.

For example, the Nginx image contains the files and configuration
required to run the Nginx web server.

When we run:

```bash
docker run nginx
```

Docker uses the Nginx image to create and start a container.

If the image is not available locally, Docker attempts to
pull it from the configured registry.

---

## Image vs Container

| Docker Image | Docker Container |
|---|---|
| Template used to create containers | Running or stopped instance of an image |
| Read-only image layers | Image layers plus a writable container layer |
| Can be shared through a registry | Usually runs on a Docker host |
| Created using a Dockerfile or imported | Created using commands such as `docker run` |

Example:

```bash
docker pull nginx
```

Downloads the Nginx image.

```bash
docker run -d --name webserver nginx
```

Creates and starts a container using that image.

---

## Docker Image Commands

### 1. List Docker Images

```bash
docker images
```

Displays images stored locally.

Alternative command:

```bash
docker image ls
```

### 2. List All Images

```bash
docker images -a
```

Displays all locally stored images, including intermediate
images that may be present.

### 3. Display Image IDs Only

```bash
docker images -q
```

Displays image IDs.

### 4. Display Image IDs Without Duplicates

```bash
docker images -q --no-trunc
```

Displays full image IDs. Multiple tags can refer to the same
image ID, so duplicate IDs may appear.

### 5. Search Docker Hub

```bash
docker search nginx
```

Searches Docker Hub for images matching the specified term.

Note: Search results are not a security or quality guarantee.
Review the image publisher and documentation before using an image.

---

## Pull Images

The `docker pull` command downloads an image from a registry.

### 1. Pull an Image

```bash
docker pull nginx
```

Downloads the Nginx image.

### 2. Pull a Specific Version

```bash
docker pull nginx:1.27
```

Downloads the image with the specified tag.

### 3. Pull Ubuntu Image

```bash
docker pull ubuntu
```

Downloads the Ubuntu image.

### 4. Pull a Specific Ubuntu Version

```bash
docker pull ubuntu:24.04
```

Downloads Ubuntu 24.04.

### 5. Pull an Image from a Registry

```bash
docker pull docker.io/library/nginx:latest
```

Image reference format:

```text
REGISTRY/NAMESPACE/IMAGE:TAG
```

Example:

```text
docker.io/library/nginx:latest
```

Here:

- `docker.io` - Registry
- `library` - Official image namespace
- `nginx` - Image name
- `latest` - Image tag

The registry and namespace may be omitted when Docker
can use their default values.

---

## Inspect Images

### 1. Inspect an Image

```bash
docker image inspect nginx
```

Displays detailed image information in JSON format.

Information includes:

- Image ID
- Repository tags
- Architecture
- Operating system
- Image configuration
- Environment variables
- Image layers

### 2. Display Image ID

```bash
docker image inspect -f '{{.Id}}' nginx
```

Displays the image ID.

### 3. Display Image Architecture

```bash
docker image inspect -f '{{.Architecture}}' nginx
```

Displays the image architecture.

### 4. Display Image Operating System

```bash
docker image inspect -f '{{.Os}}' nginx
```

Displays the operating system associated with the image.

### 5. Display Image Size

```bash
docker image inspect -f '{{.Size}}' nginx
```

Displays the image size in bytes.

---

## Image Tags

An image tag is a label used to identify a particular image
version or release.

For example:

```text
nginx:latest
nginx:1.27
nginx:1.27-alpine
```

The tag is not necessarily a unique immutable identifier.
A registry can update a tag to point to a different image.

### 1. Pull a Specific Tag

```bash
docker pull nginx:1.27
```

### 2. Tag an Existing Image

```bash
docker tag nginx:latest mynginx:v1
```

This creates another tag referring to the same image.

### 3. Tag an Image for Docker Hub

```bash
docker tag nginx:latest YOUR_USERNAME/mynginx:v1
```

Replace `YOUR_USERNAME` with your Docker Hub username.

### 4. List Image Tags

```bash
docker images
```

Example output:

```text
REPOSITORY          TAG       IMAGE ID
nginx               latest    abc123
mynginx             v1        abc123
```

Both tags can refer to the same underlying image ID.

---

## Image Layers

Docker images are built using layers.

Each instruction in a Dockerfile may create a new filesystem
layer, depending on the instruction and build process.

Example Dockerfile:

```dockerfile
FROM ubuntu:24.04
RUN apt-get update
RUN apt-get install -y nginx
COPY index.html /var/www/html/
```

Conceptually, the image contains:

1. Base Ubuntu image layers
2. Layer containing package installation changes
3. Layer containing Nginx installation changes
4. Layer containing the copied application file

Image layers are read-only and can be shared between images.

When a container is created, Docker adds a writable layer
on top of the image layers.

### Benefits of Image Layers

- Reuse of common image layers
- Reduced storage duplication
- Faster image builds through caching
- Efficient image distribution

---

## Image History

### 1. Display Image History

```bash
docker history nginx
```

Displays the history of image layers and build instructions.

### 2. Display Full Commands

```bash
docker history --no-trunc nginx
```

Displays complete command information without truncation.

### 3. Display Image History Without Headers

```bash
docker history -q nginx
```

Displays layer IDs.

---

## Remove Images

### 1. Remove an Image

```bash
docker rmi nginx
```

Removes the image if it is not being used by a container
and no other restrictions prevent its removal.

### 2. Remove an Image by ID

```bash
docker rmi IMAGE_ID
```

Replace `IMAGE_ID` with the actual image ID.

### 3. Remove a Specific Tag

```bash
docker rmi nginx:1.27
```

Removes the specified tag.

If another tag references the same image, the image data
may remain available through that tag.

### 4. Remove an Image Forcefully

```bash
docker rmi -f IMAGE_ID
```

Forcefully removes the image reference.

Use this command carefully, especially when working with
images used by existing containers.

### 5. Remove Unused Images

```bash
docker image prune
```

Removes dangling images by default.

To remove all images not referenced by any container:

```bash
docker image prune -a
```

> Warning: Image pruning can remove images you may want to
> reuse later. Review the command before running it.

---

## Save and Load Images

Docker provides commands to transfer images between systems.

### 1. Save an Image to a TAR File

```bash
docker save -o nginx-image.tar nginx:latest
```

Saves the image and its layers to a TAR archive.

### 2. Load an Image from a TAR File

```bash
docker load -i nginx-image.tar
```

Loads the image into the local Docker image store.

### 3. Save Multiple Images

```bash
docker save -o images.tar nginx:latest ubuntu:24.04
```

Saves multiple images into one archive.

### 4. Verify Loaded Images

```bash
docker images
```

---

## Practical Example

### Download, Tag, Inspect, and Run an Image

Step 1: Pull the Nginx image.

```bash
docker pull nginx:latest
```

Step 2: List local images.

```bash
docker images
```

Step 3: Inspect the image.

```bash
docker image inspect nginx:latest
```

Step 4: Display image history.

```bash
docker history nginx:latest
```

Step 5: Create a custom tag.

```bash
docker tag nginx:latest mynginx:v1
```

Step 6: Run a container using the tagged image.

```bash
docker run -d \
  --name myweb \
  -p 8080:80 \
  mynginx:v1
```

Step 7: Verify the container.

```bash
docker ps
```

Step 8: Test the application.

```bash
curl http://localhost:8080
```

Step 9: Stop and remove the container.

```bash
docker stop myweb
docker rm myweb
```

Step 10: Remove the custom tag.

```bash
docker rmi mynginx:v1
```

---

## Common Issues

### 1. Image Not Found

Error:

```text
Unable to find image locally
```

Docker may attempt to pull the image automatically.

If the pull fails, verify:

```bash
docker pull nginx
```

Check the image name and tag.

### 2. Image Pull Access Denied

Error:

```text
pull access denied
```

Possible reasons:

- Image name is incorrect
- Repository is private
- Authentication is required
- User does not have permission

For a private Docker Hub repository:

```bash
docker login
```

Then pull the image:

```bash
docker pull YOUR_USERNAME/IMAGE_NAME:TAG
```

### 3. Cannot Remove Image

Error:

```text
image is being used by a container
```

List all containers:

```bash
docker ps -a
```

Remove the container using the image if it is no longer
required, then remove the image.

### 4. Image Tag Already Exists

Tagging an image with an existing tag can update that tag
to refer to another image.

Check local images:

```bash
docker images
```

Use a unique tag for each release when appropriate.

---

## Interview Questions

### 1. What is a Docker image?

A Docker image is a read-only template containing the
filesystem and configuration required to create a container.

### 2. What is the difference between an image and a container?

An image is the template.

A container is an instance created from an image, with its
own writable layer and runtime configuration.

### 3. What are Docker image layers?

Image layers are read-only filesystem changes that form
the image. Layers can be shared between images.

### 4. What is the purpose of the `docker pull` command?

It downloads an image from a registry to the local Docker
image store.

### 5. What is the difference between `docker pull` and `docker run`?

`docker pull` downloads an image.

`docker run` creates and starts a container. If the image
is missing locally, Docker may pull it automatically.

### 6. What is a Docker image tag?

A tag is a human-readable label used to identify an image
version or variant.

Example:

```text
nginx:1.27
```

### 7. What is the `latest` tag?

`latest` is a conventional tag name. It does not guarantee
that the image is the newest version or a stable release.

### 8. What is the difference between `docker save` and `docker export`?

`docker save` saves an image, including its image layers
and tags, into an archive.

`docker export` exports a container's filesystem as a TAR
archive. It does not preserve the image's layer history
or image configuration in the same way.

### 9. How can you check the layers of an image?

Use:

```bash
docker history IMAGE_NAME
```

### 10. How can you reduce Docker image size?

- Use a smaller suitable base image
- Use multi-stage builds
- Remove unnecessary packages
- Avoid copying unnecessary files
- Use `.dockerignore`
- Combine related operations where appropriate
- Remove temporary build files in the same layer

### 11. Can multiple tags refer to the same image?

Yes. Multiple tags can point to the same image ID.

### 12. Are Docker image tags immutable?

No. Tags can be moved to point to different images.
For stronger identity, use image digests.

---

## Next Module

Continue to:

[04 - Docker Containers](../04-docker-containers/)
