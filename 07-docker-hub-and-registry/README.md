
# 07 — Docker Hub and Registry

## Overview

A Docker registry is a service used to store and distribute Docker images.

Docker Hub is a popular public Docker registry where developers can upload, download, and share images.

Example workflow:

```text
Developer → Build Image → Push to Registry
                         ↓
                  Docker Hub
                         ↓
                 Pull Image
                         ↓
                 Docker Server
                         ↓
                 Run Container
```

Docker registries are commonly used in:

- Application deployment
- CI/CD pipelines
- Sharing images between developers
- Storing private application images
- Kubernetes image distribution

---

## 1. What is Docker Hub?

Docker Hub is a hosted registry provided by Docker.

Website:

https://hub.docker.com/

Docker Hub allows you to:

- Store Docker images
- Share public images
- Store private images
- Pull images from other developers
- Manage image repositories and tags

Examples of official images available on Docker Hub:

```text
nginx
ubuntu
alpine
redis
mysql
postgres
```

---

## 2. Registry vs Repository vs Image

### Registry

A registry is the service that stores Docker images.

Examples:

```text
Docker Hub
Amazon ECR
GitHub Container Registry
```

### Repository

A repository is a collection of related image versions.

Example:

```text
swapnil/myapp
```

### Image Tag

A tag identifies a particular version of an image.

Example:

```text
swapnil/myapp:v1
swapnil/myapp:v2
```

Complete image reference:

```text
REGISTRY/USERNAME/REPOSITORY:TAG
```

Example:

```text
docker.io/swapnil/myapp:v1
```

Here:

- `docker.io` is the Docker Hub registry.
- `swapnil` is the Docker Hub username or namespace.
- `myapp` is the repository name.
- `v1` is the image tag.

---

## 3. Create a Docker Hub Repository

1. Open https://hub.docker.com/
2. Sign in to your Docker Hub account.
3. Navigate to your repositories.
4. Create a new repository.
5. Enter a repository name, for example `myapp`.
6. Choose public or private visibility.
7. Create the repository.

Example repository:

```text
swapnil/myapp
```

Replace `swapnil` with your own Docker Hub username.

---

## 4. Login to Docker Hub

Login using Docker CLI:

```bash
docker login
```

Docker will prompt you to authenticate.

For accounts using two-factor authentication, use a Docker Hub personal access token where required.

You can also specify the registry:

```bash
docker login docker.io
```

After successful authentication, Docker stores credentials using its configured credential storage mechanism.

---

## 5. Build an Image for Docker Hub

Suppose you have already created a Dockerfile.

Build the image:

```bash
docker build -t myapp:v1 .
```

Check the image:

```bash
docker images
```

Example:

```text
REPOSITORY   TAG   IMAGE ID
myapp        v1    abc123
```

Docker Hub requires the image to be tagged with your Docker Hub namespace before pushing.

---

## 6. Tag an Image for Docker Hub

Syntax:

```bash
docker tag SOURCE_IMAGE USERNAME/REPOSITORY:TAG
```

Example:

```bash
docker tag myapp:v1 swapnil/myapp:v1
```

Verify:

```bash
docker images
```

You should see both references:

```text
REPOSITORY       TAG
myapp            v1
swapnil/myapp    v1
```

Both tags point to the same image ID.

---

## 7. Push an Image to Docker Hub

Push the image:

```bash
docker push swapnil/myapp:v1
```

Docker uploads the image layers and manifest to Docker Hub.

After the push completes, the image will be available in your Docker Hub repository.

You can verify it by opening your repository on Docker Hub.

---

## 8. Pull an Image from Docker Hub

Pull an image:

```bash
docker pull swapnil/myapp:v1
```

Check the image:

```bash
docker images
```

Run the image:

```bash
docker run -d --name myapp-container swapnil/myapp:v1
```

For a web application, publish the required port:

```bash
docker run -d \
  --name myapp-container \
  -p 8080:80 \
  swapnil/myapp:v1
```

---

## 9. Push and Pull Different Versions

Build version 1:

```bash
docker build -t myapp:v1 .
```

Tag it:

```bash
docker tag myapp:v1 swapnil/myapp:v1
```

Push it:

```bash
docker push swapnil/myapp:v1
```

Now build version 2:

```bash
docker build -t myapp:v2 .
```

Tag and push:

```bash
docker tag myapp:v2 swapnil/myapp:v2
docker push swapnil/myapp:v2
```

Your repository can now contain:

```text
swapnil/myapp:v1
swapnil/myapp:v2
```

Pull a specific version:

```bash
docker pull swapnil/myapp:v1
```

---

## 10. Public vs Private Repository

### Public Repository

A public repository allows other users to pull images without signing in.

Example:

```bash
docker pull swapnil/myapp:v1
```

Public repositories are useful for:

- Open-source projects
- Learning and tutorials
- Sharing images with the community

### Private Repository

A private repository restricts access to authorized users.

Users generally need to authenticate and have permission to access the repository.

Login:

```bash
docker login
```

Pull:

```bash
docker pull swapnil/myapp:v1
```

Private repositories are useful for:

- Company applications
- Internal tools
- Production images
- Proprietary software

---

## 11. Logout from Docker Hub

Logout:

```bash
docker logout
```

Or specify Docker Hub:

```bash
docker logout docker.io
```

This removes the stored authentication entry for that registry from Docker's configured credential store.

---

## 12. Image Digest

An image can also be identified by its digest.

Example:

```text
nginx@sha256:abcdef123456...
```

A digest identifies a specific image manifest or index by its content hash.

Tags can be moved to point to another image, but a digest is content-addressed.

Pull by digest:

```bash
docker pull nginx@sha256:YOUR_DIGEST
```

Use the actual digest shown by your registry.

Digest references are useful when you need to deploy a specific image content rather than rely on a mutable tag.

---

## 13. Create a Local Docker Registry

Docker also provides a registry image that can be used to run a registry on your own server.

Start a local registry:

```bash
docker run -d \
  -p 5000:5000 \
  --name local-registry \
  --restart=always \
  registry:2
```

Check the container:

```bash
docker ps
```

The registry is available at:

```text
localhost:5000
```

### Tag an image for the local registry

```bash
docker tag myapp:v1 localhost:5000/myapp:v1
```

### Push to the local registry

```bash
docker push localhost:5000/myapp:v1
```

### Pull from the local registry

```bash
docker pull localhost:5000/myapp:v1
```

### Run the image

```bash
docker run -d \
  --name local-app \
  localhost:5000/myapp:v1
```

This demonstrates a basic self-hosted registry.

For production use, configure TLS, authentication, storage persistence, backups, and access controls. Do not expose an unauthenticated registry publicly.

---

## 14. Common Errors

### Error: denied: requested access to the resource is denied

Possible causes:

- You are not logged in.
- The repository name is incorrect.
- The image is tagged with the wrong username.
- You do not have permission to push to the repository.

Check login:

```bash
docker login
```

Check image tags:

```bash
docker images
```

### Error: repository does not exist

Make sure the repository exists on Docker Hub or that you have permission to access it.

### Error: unauthorized

Authenticate with Docker Hub and verify that your account has access to the repository.

### Error: image not found

Check the repository name and tag.

Example:

```bash
docker pull swapnil/myapp:v1
```

The repository and tag must match the image that was pushed.

---

## 15. Interview Questions

### Q1. What is Docker Hub?

Docker Hub is a hosted Docker registry used to store and distribute Docker images.

### Q2. What is a Docker registry?

A registry is a service that stores and distributes container images.

### Q3. What is the difference between a registry and a repository?

A registry is the image storage service. A repository is a collection of related images and tags within that registry.

### Q4. What is the purpose of `docker push`?

It uploads an image to a registry.

### Q5. What is the purpose of `docker pull`?

It downloads an image from a registry.

### Q6. Why do we tag an image before pushing it?

The tag identifies the image repository and version where the image should be pushed.

### Q7. What is the difference between a public and private repository?

Public images can generally be pulled by anyone. Private images require authentication and permission.

### Q8. What is an image digest?

A digest is a content-based identifier used to identify a specific image manifest or index.

### Q9. Can we run our own Docker registry?

Yes. The Docker Registry image can be used to host a private registry.

### Q10. What is the difference between Docker Hub and Amazon ECR?

Docker Hub is a general hosted registry. Amazon ECR is AWS's managed container image registry, which integrates with AWS identity and access management.

---

## Summary

- Docker Hub is a hosted Docker registry.
- A registry stores and distributes Docker images.
- A repository contains related image versions.
- Tags identify image versions.
- `docker login` authenticates with a registry.
- `docker push` uploads an image.
- `docker pull` downloads an image.
- Public repositories allow broad access; private repositories require authorization.
- A local registry can be hosted using the Docker Registry image.
- Use secure registry configuration for production workloads.

## Next Module

[08 — Docker Volumes](../08-docker-volumes/)
