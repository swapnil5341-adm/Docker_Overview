
# 16. Docker Troubleshooting

Docker troubleshooting involves identifying why a container, image, network, volume, or Docker service is not working as expected.

Common Docker problems include:

- Container exits immediately
- Container keeps restarting
- Image pull fails
- Port is already in use
- Permission denied
- Application cannot connect to another container
- Container cannot access the internet
- Volume mount problems
- Docker daemon is not running
- Container runs out of memory or disk space

This module provides a systematic troubleshooting approach.

---

## 1. Start with Basic Docker Commands

When something goes wrong, start by checking the Docker environment.

### Check Docker version

```bash
docker version
```

### Check Docker daemon information

```bash
docker info
```

### Check whether Docker is running

On Amazon Linux or Ubuntu:

```bash
sudo systemctl status docker
```

Start Docker if it is stopped:

```bash
sudo systemctl start docker
```

Enable Docker to start automatically after reboot:

```bash
sudo systemctl enable docker
```

### Check running containers

```bash
docker ps
```

### Check all containers, including stopped ones

```bash
docker ps -a
```

### Check images

```bash
docker images
```

---

## 2. Troubleshooting Workflow

Use this workflow when a container is not working.

```text
Container not working
        |
        v
Check docker ps -a
        |
        v
Check container status
        |
        +---- Exited?
        |       |
        |       v
        |   Check docker logs
        |
        +---- Restarting?
        |       |
        |       v
        |   Check logs and exit code
        |
        +---- Running?
                |
                v
        Check application, ports,
        networking and resources
```

Useful commands:

```bash
docker ps -a
docker logs <container_name>
docker inspect <container_name>
docker stats
```

---

## 3. Container Exits Immediately

A container may stop immediately after starting if its main process finishes or fails.

Example:

```bash
docker run alpine:3.20
```

The container exits because no long-running command was provided.

Check its status:

```bash
docker ps -a
```

View its exit code:

```bash
docker inspect \
  --format='{{.State.ExitCode}}' \
  <container_name>
```

View the logs:

```bash
docker logs <container_name>
```

### Keep a test container running

```bash
docker run -d \
  --name test-container \
  alpine:3.20 \
  sleep 3600
```

Check:

```bash
docker ps
```

A container stays running while its main process continues running.

---

## 4. Container Keeps Restarting

A container may repeatedly restart because its application process crashes.

Check the status:

```bash
docker ps -a
```

View logs:

```bash
docker logs --tail 100 <container_name>
```

Check restart count:

```bash
docker inspect \
  --format='{{.RestartCount}}' \
  <container_name>
```

Check the exit code:

```bash
docker inspect \
  --format='{{.State.ExitCode}}' \
  <container_name>
```

Check whether it was OOM-killed:

```bash
docker inspect \
  --format='{{.State.OOMKilled}}' \
  <container_name>
```

Common causes:

- Application configuration error
- Missing environment variables
- Database connection failure
- Incorrect startup command
- Missing dependencies
- Memory limit exceeded

Fix the application or configuration issue rather than repeatedly restarting the container.

---

## 5. Permission Denied While Using Docker

Example error:

```text
permission denied while trying to connect to the Docker daemon socket
```

This may happen when the current user does not have permission to access the Docker socket.

Try:

```bash
sudo docker ps
```

If it works with `sudo`, the issue is likely related to Docker socket permissions or user group membership.

### Add a user to the Docker group

On Linux:

```bash
sudo usermod -aG docker $USER
```

Log out and log in again, or start a new session with the updated group membership.

Verify:

```bash
groups
```

Then:

```bash
docker ps
```

Important: Membership in the Docker group grants highly privileged access to the Docker daemon and can effectively provide root-level control over the host. Only grant it to trusted users.

---

## 6. Docker Daemon Is Not Running

Example error:

```text
Cannot connect to the Docker daemon
```

Check Docker service status:

```bash
sudo systemctl status docker
```

Start the service:

```bash
sudo systemctl start docker
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Check Docker logs:

```bash
sudo journalctl -u docker --no-pager -n 100
```

Follow Docker service logs:

```bash
sudo journalctl -u docker -f
```

If Docker fails to start, inspect the service logs for configuration, storage, or daemon errors.

---

## 7. Image Pull Failed

Example:

```text
Error response from daemon:
pull access denied
```

Possible causes:

- Image name is incorrect
- Image tag does not exist
- Image is private
- User is not authenticated
- Registry access is restricted

Check the image name:

```bash
docker pull nginx:latest
```

For a private Docker Hub image:

```bash
docker login
```

Then pull the image:

```bash
docker pull username/image-name:tag
```

Check available local images:

```bash
docker images
```

For private registries, verify the registry URL, credentials, and repository permissions.

---

## 8. Port Already in Use

Example:

```text
Bind for 0.0.0.0:8080 failed:
port is already allocated
```

This means another process or container is already using the host port.

Check running containers:

```bash
docker ps
```

Check which container is using the port:

```bash
docker ps --filter publish=8080
```

On Linux, check the host process:

```bash
sudo ss -lntp | grep :8080
```

Use another host port:

```bash
docker run -d \
  --name nginx-demo \
  -p 8081:80 \
  nginx
```

Access the application at:

```text
http://localhost:8081
```

The host port is 8081, while the container port remains 80.

---

## 9. Container Cannot Access the Internet

First, check whether the container is connected to a Docker network.

```bash
docker inspect \
  --format='{{json .NetworkSettings.Networks}}' \
  <container_name>
```

Check available networks:

```bash
docker network ls
```

Inspect the default bridge network:

```bash
docker network inspect bridge
```

Test connectivity from a container that has the required tools:

```bash
docker exec -it <container_name> sh
```

Inside the container:

```bash
ping 8.8.8.8
```

Note: Some images do not include `ping`, and some networks block ICMP. A failed ping alone does not prove that internet connectivity is unavailable.

You can test DNS separately:

```bash
nslookup google.com
```

If the command is not installed, use a diagnostic image that includes DNS tools.

Common causes:

- DNS configuration issue
- Host firewall rules
- Proxy configuration
- Incorrect Docker network configuration
- Cloud security group or network ACL restrictions
- Host networking or routing problems

---

## 10. Container Cannot Communicate with Another Container

Suppose you have two containers:

```text
web
database
```

If they are connected to the same user-defined bridge network, they can usually communicate using container names.

Create a network:

```bash
docker network create app-network
```

Run a database container:

```bash
docker run -d \
  --name database \
  --network app-network \
  -e MYSQL_ROOT_PASSWORD=example \
  mysql:8
```

Run another container on the same network:

```bash
docker run -d \
  --name web \
  --network app-network \
  nginx
```

The application can use the hostname:

```text
database
```

as the database host, provided the database service is listening and the application uses the correct port and credentials.

Check network membership:

```bash
docker network inspect app-network
```

Important: The example password is for demonstration only. Do not use it in production.

---

## 11. Volume Mount Problems

A container may fail to access files because of incorrect mount paths or host permissions.

Check mounts:

```bash
docker inspect \
  --format='{{json .Mounts}}' \
  <container_name>
```

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect <volume_name>
```

### Check bind mount permissions

Example:

```bash
docker run -d \
  --name volume-demo \
  -v "$PWD/data:/app/data" \
  alpine:3.20 \
  sleep 3600
```

Check the host directory:

```bash
ls -ld "$PWD/data"
```

If the container runs as a non-root user, ensure that the user has the required permissions on the mounted directory.

Avoid using broad permissions such as `chmod 777` as a routine fix. Correct the ownership and permissions for the specific application user.

---

## 12. Container Has No Shell

Some minimal or distroless images do not include `bash` or `sh`.

This command may fail:

```bash
docker exec -it <container_name> bash
```

Try:

```bash
docker exec -it <container_name> sh
```

If the image has no shell, you may not be able to open an interactive shell inside it.

Alternative troubleshooting methods include:

```bash
docker logs <container_name>
```

```bash
docker inspect <container_name>
```

You can also use a separate diagnostic container on the same network to test connectivity.

---

## 13. Container Uses Too Much CPU or Memory

Monitor resource usage:

```bash
docker stats
```

Check a specific container:

```bash
docker stats <container_name>
```

Inspect configured limits:

```bash
docker inspect <container_name>
```

Check whether the container was OOM-killed:

```bash
docker inspect \
  --format='{{.State.OOMKilled}}' \
  <container_name>
```

You can configure limits when creating a container:

```bash
docker run -d \
  --name limited-app \
  --memory 512m \
  --cpus 1.0 \
  nginx
```

For an existing container:

```bash
docker update \
  --memory 512m \
  --cpus 1.0 \
  <container_name>
```

---

## 14. Docker Disk Space Issues

Docker images, containers, build cache, and volumes can consume significant disk space.

Check host disk usage:

```bash
df -h
```

Check Docker disk usage:

```bash
docker system df
```

Display detailed Docker disk usage:

```bash
docker system df -v
```

Check images:

```bash
docker images
```

Check containers:

```bash
docker ps -a
```

Check volumes:

```bash
docker volume ls
```

Do not remove volumes blindly because they may contain persistent application data.

See the cleanup module:

[17. Docker Cleanup](../17-docker-cleanup/README.md)

---

## 15. Docker Build Failed

If a Docker image build fails, read the error message from the build output.

Build with plain progress output:

```bash
docker build --progress=plain -t myapp .
```

Build without using the cache:

```bash
docker build --no-cache -t myapp .
```

Common build errors:

### File not found

```text
COPY failed: file not found in build context
```

Check:

- File path
- Build context
- `.dockerignore`
- Dockerfile location

### Package installation failed

Check:

- Package name
- Package repository availability
- Network connectivity
- Base image compatibility

### Build command failed

Check the command used in the Dockerfile:

```dockerfile
RUN npm install
```

or:

```dockerfile
RUN apt-get update
```

Run the same command in a suitable environment to identify the issue.

---

## 16. Docker Compose Troubleshooting

Check the Compose configuration:

```bash
docker compose config
```

List services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

View logs for one service:

```bash
docker compose logs app
```

Follow logs:

```bash
docker compose logs -f app
```

Recreate services:

```bash
docker compose up -d --force-recreate
```

If the application depends on a database, remember that starting the database container does not necessarily mean the database is ready to accept connections.

Use application retries or an appropriate health check and readiness mechanism.

---

## 17. Check Container Health

A container can be running while its application is unhealthy.

Check health status:

```bash
docker ps
```

Inspect health details:

```bash
docker inspect \
  --format='{{json .State.Health}}' \
  <container_name>
```

A Dockerfile can define a health check:

```dockerfile
FROM nginx:alpine

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -q -O /dev/null http://localhost/ || exit 1
```

The health check reports whether the application responds to the configured test.

A health check does not automatically repair the application. Use monitoring and appropriate recovery mechanisms to handle unhealthy services.

---

## 18. Useful Troubleshooting Commands

| Command | Purpose |
|---|---|
| `docker ps -a` | List all containers |
| `docker logs <container>` | View container logs |
| `docker inspect <container>` | Inspect container configuration |
| `docker stats` | Monitor resource usage |
| `docker top <container>` | View container processes |
| `docker events` | Monitor Docker events |
| `docker network ls` | List Docker networks |
| `docker network inspect <network>` | Inspect network configuration |
| `docker volume ls` | List volumes |
| `docker system df` | Check Docker disk usage |
| `docker info` | Check Docker engine information |
| `docker compose ps` | List Compose services |
| `docker compose logs` | View Compose logs |

---

## 19. Practical Troubleshooting Scenario

A container is not accessible on port 8080.

### Step 1: Check container status

```bash
docker ps -a
```

### Step 2: Check logs

```bash
docker logs <container_name>
```

### Step 3: Check port mapping

```bash
docker port <container_name>
```

### Step 4: Inspect the container

```bash
docker inspect <container_name>
```

### Step 5: Check whether the host port is in use

```bash
sudo ss -lntp | grep :8080
```

### Step 6: Test the application locally

```bash
curl -v http://localhost:8080
```

### Step 7: Check host firewall and cloud networking

If the application works locally but is not accessible externally, check:

- Host firewall
- AWS security group inbound rules
- Network ACLs
- Correct public or private IP
- Application listening address

For an EC2 instance, ensure the security group allows the required inbound port from the intended source IP range.

---

## 20. Interview Questions

1. How do you troubleshoot a Docker container that exits immediately?
2. What is the difference between `docker ps` and `docker ps -a`?
3. How do you troubleshoot a container that keeps restarting?
4. How do you check container logs?
5. How do you resolve Docker permission denied errors?
6. How do you troubleshoot a port already in use?
7. How do you check whether a container was OOM-killed?
8. How do you troubleshoot Docker network connectivity?
9. How do you inspect Docker volumes?
10. How do you troubleshoot a failed Docker image build?
11. How do you check Docker disk usage?
12. What is the difference between a running container and a healthy container?
13. How would you troubleshoot a Docker application running on an EC2 instance but not accessible from the internet?

---

## Summary

- Start troubleshooting with `docker ps -a`.
- Use `docker logs` to identify application errors.
- Use `docker inspect` to examine container configuration and state.
- Check Docker daemon status and service logs.
- Verify port mappings and host port availability.
- Check Docker networks and DNS when containers cannot communicate.
- Verify volume paths and permissions.
- Monitor CPU, memory, and disk usage.
- Check health status separately from container running status.
- For EC2 workloads, verify security groups and host firewall rules.

---

## Next Module

[17. Docker Cleanup](../17-docker-cleanup/README.md)
