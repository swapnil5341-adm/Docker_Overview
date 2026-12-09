
# 14. Docker Security

Docker security is important because containers run applications that may access host resources, networks, files, and system capabilities.

A poorly secured container can increase the risk of:

- Unauthorized access
- Privilege escalation
- Sensitive data exposure
- Container escape vulnerabilities
- Compromised images
- Attacks against the Docker host

This module covers practical Docker security best practices.

---

## 1. Run Containers as a Non-Root User

By default, many Docker images run processes as the root user inside the container.

Although container root is not automatically the same as host root, running as root increases the impact of a container compromise.

Check the user inside a container:

```bash
docker run --rm alpine:3.20 id
```

Output may look like:

```text
uid=0(root) gid=0(root)
```

Run a container as a non-root user:

```bash
docker run --rm \
  --user 1000:1000 \
  alpine:3.20 \
  id
```

Output:

```text
uid=1000 gid=1000
```

The `--user` option specifies the user and optionally the group ID.

### Configure a non-root user in a Dockerfile

```dockerfile
FROM alpine:3.20

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

USER appuser

CMD ["id"]
```

Build and run:

```bash
docker build -t nonroot-demo .
docker run --rm nonroot-demo
```

The application runs as `appuser` instead of root.

---

## 2. Use Trusted and Minimal Images

Use official or trusted images whenever possible.

Examples:

```bash
docker pull nginx
docker pull alpine:3.20
docker pull node:22-alpine
```

Avoid downloading images from unknown publishers without checking their source.

### Prefer smaller images

Smaller images generally contain fewer packages and reduce the potential attack surface.

For example, consider:

```dockerfile
FROM node:22
```

versus:

```dockerfile
FROM node:22-alpine
```

The Alpine-based image is generally smaller, but compatibility should be tested because Alpine uses musl libc rather than glibc.

### Pin image versions

Avoid relying on a mutable tag such as:

```dockerfile
FROM nginx:latest
```

Prefer a specific version:

```dockerfile
FROM nginx:1.27
```

For stronger reproducibility, pin the image by digest:

```dockerfile
FROM nginx:1.27@sha256:<verified-image-digest>
```

Replace the placeholder with a real digest obtained from a trusted registry.

---

## 3. Scan Docker Images for Vulnerabilities

Image scanning helps identify known vulnerabilities in operating system packages and application dependencies.

One option is Docker Scout, where available.

Example:

```bash
docker scout quickview nginx:latest
```

Scan an image:

```bash
docker scout cves nginx:latest
```

You can also use other image scanning tools, such as:

- Trivy
- Grype
- Clair

Example using Trivy:

```bash
trivy image nginx:latest
```

Scanning does not guarantee that an image is secure. Review findings, update vulnerable packages, and rebuild images regularly.

---

## 4. Drop Unnecessary Linux Capabilities

Linux capabilities divide root privileges into smaller permissions.

Docker containers receive a default set of capabilities. You can remove unnecessary capabilities to reduce the container's privileges.

Drop all capabilities:

```bash
docker run -d \
  --name secure-nginx \
  --cap-drop ALL \
  nginx
```

Some applications require specific capabilities.

For example, binding to ports below 1024 may require `NET_BIND_SERVICE`:

```bash
docker run -d \
  --name secure-nginx \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  -p 80:80 \
  nginx
```

Only add capabilities that the application actually requires.

---

## 5. Prevent Privilege Escalation

Use the `no-new-privileges` security option to prevent processes inside the container from gaining additional privileges through mechanisms such as setuid or setgid executables.

```bash
docker run -d \
  --name no-privilege-demo \
  --security-opt no-new-privileges:true \
  alpine:3.20 \
  sleep 3600
```

This adds a security restriction to the container's processes.

---

## 6. Use a Read-Only Filesystem

A read-only root filesystem prevents applications from modifying files in the container's root filesystem.

```bash
docker run -d \
  --name readonly-demo \
  --read-only \
  nginx
```

Some applications need writable directories for temporary files, caches, or runtime data.

You can provide a temporary writable filesystem using `--tmpfs`:

```bash
docker run -d \
  --name readonly-nginx \
  --read-only \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/run \
  nginx
```

Depending on the image and application, additional writable paths may be required.

Test read-only configurations carefully before using them in production.

---

## 7. Limit Container Resources

Resource limits help protect the host from excessive CPU or memory consumption.

```bash
docker run -d \
  --name resource-secure-demo \
  --memory 256m \
  --cpus 1.0 \
  nginx
```

This configures:

- Memory limit: 256 MB
- CPU limit: approximately 1 CPU

Resource limits are useful for preventing resource exhaustion, but they do not replace other security controls.

See the previous module:

[13. Docker Resource Limits](../13-docker-resource-limits/README.md)

---

## 8. Do Not Expose the Docker Socket

The Docker socket is commonly located at:

```text
/var/run/docker.sock
```

It allows clients to communicate with the Docker daemon.

Avoid mounting the Docker socket into containers unnecessarily:

```bash
docker run -v /var/run/docker.sock:/var/run/docker.sock ...
```

Access to the Docker socket can provide powerful control over the Docker host. A compromised container with access to the socket may be able to create privileged containers or access host resources.

Treat Docker socket access as highly privileged.

---

## 9. Protect Sensitive Data

Avoid storing passwords, API keys, or tokens in:

- Dockerfiles
- Image layers
- Git repositories
- Public container images
- Application logs

Do not write secrets like this:

```dockerfile
ENV DB_PASSWORD=mysecretpassword
```

This can expose the password through image configuration and inspection.

### Use environment files for local development

Create a `.env` file:

```env
DB_USER=appuser
DB_PASSWORD=change_this_password
```

Add it to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Pass it to a container:

```bash
docker run --env-file .env myapp:latest
```

Environment files are convenient for development, but they are not a secure secrets manager. Values may still be visible through container configuration and inspection.

### Use secrets management in production

For production environments, consider:

- Docker Swarm secrets
- AWS Secrets Manager
- AWS Systems Manager Parameter Store
- Kubernetes Secrets with appropriate encryption and access controls
- A dedicated secrets management platform

---

## 10. Use Docker Secrets with Compose

Docker Compose supports secrets for services.

Create a secret file:

```bash
mkdir -p secrets
echo "example-password" > secrets/db_password.txt
```

Example `compose.yaml`:

```yaml
services:
  app:
    image: alpine:3.20
    command: ["sh", "-c", "cat /run/secrets/db_password && sleep 3600"]
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

Start the service:

```bash
docker compose up -d
```

The secret is made available to the service as a file:

```text
/run/secrets/db_password
```

This Compose file-based secret is useful for local development, but the source file still exists on the host. Protect it and do not commit it to Git.

Docker Swarm secrets provide additional managed handling for Swarm services.

---

## 11. Use Docker User Namespace Remapping

User namespace remapping can map container user IDs to different user IDs on the host.

This helps reduce the impact of processes running as root inside a container.

Docker supports user namespace remapping through the daemon's `userns-remap` configuration.

Example configuration in `/etc/docker/daemon.json`:

```json
{
  "userns-remap": "default"
}
```

After configuring the daemon, restart Docker according to your operating system's service management.

For example, on Amazon Linux or Ubuntu:

```bash
sudo systemctl restart docker
```

Important:

- Existing container and volume permissions may be affected.
- Some workloads may require additional configuration.
- Test user namespace remapping before enabling it on production hosts.

---

## 12. Use Rootless Docker

Rootless Docker runs the Docker daemon and containers without requiring root privileges for the daemon.

This reduces the risk associated with a compromised Docker daemon.

Rootless Docker has some limitations and configuration requirements, including networking and storage considerations.

Refer to the official Docker documentation for installation and configuration details:

https://docs.docker.com/engine/security/rootless/

---

## 13. Apply Security Options in Docker Compose

Example `compose.yaml`:

```yaml
services:
  app:
    image: alpine:3.20
    command: ["sh", "-c", "sleep 3600"]
    user: "1000:1000"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    mem_limit: 256m
    cpus: 1.0
```

This configuration applies several security controls:

- Runs as a non-root user
- Uses a read-only root filesystem
- Drops Linux capabilities
- Prevents privilege escalation
- Limits memory and CPU usage

The application may require additional configuration or writable temporary directories depending on its behavior.

Start the service:

```bash
docker compose up -d
```

Inspect the container:

```bash
docker inspect <container_name>
```

---

## 14. Docker Security Checklist

Before deploying a container to production, review the following:

- [ ] Use trusted and maintained images
- [ ] Pin image versions or digests where appropriate
- [ ] Scan images for vulnerabilities
- [ ] Run applications as non-root users
- [ ] Drop unnecessary Linux capabilities
- [ ] Avoid privileged containers
- [ ] Avoid mounting the Docker socket
- [ ] Use read-only filesystems where possible
- [ ] Configure CPU and memory limits
- [ ] Protect secrets and credentials
- [ ] Avoid unnecessary port exposure
- [ ] Keep Docker Engine and host OS updated
- [ ] Use appropriate network isolation
- [ ] Monitor container logs and resource usage

---

## 15. Interview Questions

1. Why should Docker containers run as non-root users?
2. Is root inside a container the same as root on the host?
3. What are Linux capabilities?
4. What does `--cap-drop ALL` do?
5. What is the purpose of `no-new-privileges`?
6. How does a read-only filesystem improve container security?
7. Why should you avoid mounting `/var/run/docker.sock`?
8. How do you scan Docker images for vulnerabilities?
9. What is the difference between Docker secrets and environment variables?
10. What is Docker rootless mode?
11. What is user namespace remapping?
12. Why should you avoid using the `--privileged` option?
13. How can resource limits improve container security?
14. What security controls would you apply to a production Docker container?

---

## Summary

- Run containers as non-root users.
- Use trusted, maintained, and preferably minimal images.
- Scan images for known vulnerabilities.
- Drop unnecessary Linux capabilities.
- Prevent privilege escalation.
- Use read-only filesystems when possible.
- Avoid exposing the Docker socket.
- Protect sensitive data using proper secrets management.
- Configure resource limits.
- Consider rootless Docker and user namespace remapping.
- Keep Docker Engine and the host operating system updated.

---

## Next Module

[15. Docker Multi-Stage Builds](../15-docker-multi-stage-builds/README.md)
