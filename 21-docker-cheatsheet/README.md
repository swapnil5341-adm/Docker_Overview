
# 21 — Docker Cheatsheet

A quick reference for commonly used Docker commands.

Use this cheatsheet while working with Docker containers, images, networks, volumes, Dockerfiles, and Docker Compose.

---

## 1. Docker Installation and Information

Check Docker version:

```bash
docker --version
```

Check Docker Compose version:

```bash
docker compose version
```

Display Docker system information:

```bash
docker info
```

Check Docker disk usage:

```bash
docker system df
```

---

## 2. Docker Images

List images:

```bash
docker images
```

Pull an image:

```bash
docker pull nginx
```

Pull a specific version:

```bash
docker pull nginx:alpine
```

Build an image:

```bash
docker build -t my-image .
```

Build with a specific tag:

```bash
docker build -t my-image:v1 .
```

Remove an image:

```bash
docker rmi image_name
```

Inspect an image:

```bash
docker image inspect nginx
```

View image history:

```bash
docker history nginx
```

Tag an image:

```bash
docker tag my-image username/my-image:v1
```

Push an image:

```bash
docker push username/my-image:v1
```

---

## 3. Docker Containers

Run a container:

```bash
docker run nginx
```

Run in detached mode:

```bash
docker run -d nginx
```

Run with a name:

```bash
docker run -d --name my-nginx nginx
```

Run with port mapping:

```bash
docker run -d -p 8080:80 nginx
```

Run with environment variables:

```bash
docker run -d \
  --name my-app \
  -e APP_ENV=production \
  nginx
```

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Stop a container:

```bash
docker stop container_name
```

Start a stopped container:

```bash
docker start container_name
```

Restart a container:

```bash
docker restart container_name
```

Remove a container:

```bash
docker rm container_name
```

Remove a running container:

```bash
docker rm -f container_name
```

---

## 4. Container Logs and Inspection

View logs:

```bash
docker logs container_name
```

Follow logs:

```bash
docker logs -f container_name
```

Show the latest 100 lines:

```bash
docker logs --tail 100 container_name
```

Inspect a container:

```bash
docker inspect container_name
```

Display container resource usage:

```bash
docker stats
```

Display a specific container's resource usage:

```bash
docker stats container_name
```

---

## 5. Execute Commands Inside Containers

Open an interactive shell:

```bash
docker exec -it container_name bash
```

For Alpine or other images without Bash:

```bash
docker exec -it container_name sh
```

Execute a command:

```bash
docker exec container_name ls
```

Run a command as root:

```bash
docker exec -u 0 -it container_name sh
```

---

## 6. Docker Copy Commands

Copy a file from host to container:

```bash
docker cp file.txt container_name:/tmp/file.txt
```

Copy a file from container to host:

```bash
docker cp container_name:/tmp/file.txt ./file.txt
```

Copy a directory:

```bash
docker cp ./my-directory container_name:/tmp/
```

---

## 7. Dockerfile Quick Reference

| Instruction | Purpose |
|---|---|
| `FROM` | Defines the base image |
| `WORKDIR` | Sets the working directory |
| `COPY` | Copies files into the image |
| `ADD` | Copies files with additional features |
| `RUN` | Executes commands during image build |
| `CMD` | Defines the default command |
| `ENTRYPOINT` | Defines the main executable |
| `ENV` | Sets environment variables |
| `ARG` | Defines build-time variables |
| `EXPOSE` | Documents the container port |
| `USER` | Sets the user for subsequent instructions |
| `VOLUME` | Documents a mount point |
| `LABEL` | Adds metadata to the image |

Example Dockerfile:

```dockerfile
FROM nginx:alpine

WORKDIR /usr/share/nginx/html

COPY index.html .

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Build the image:

```bash
docker build -t my-nginx .
```

Run the container:

```bash
docker run -d -p 8080:80 my-nginx
```

---

## 8. Docker Networking

List networks:

```bash
docker network ls
```

Create a network:

```bash
docker network create my-network
```

Inspect a network:

```bash
docker network inspect my-network
```

Connect a container to a network:

```bash
docker network connect my-network container_name
```

Disconnect a container:

```bash
docker network disconnect my-network container_name
```

Run a container on a network:

```bash
docker run -d \
  --name app \
  --network my-network \
  nginx
```

Remove a network:

```bash
docker network rm my-network
```

---

## 9. Docker Volumes

List volumes:

```bash
docker volume ls
```

Create a volume:

```bash
docker volume create my-volume
```

Inspect a volume:

```bash
docker volume inspect my-volume
```

Run a container with a named volume:

```bash
docker run -d \
  --name my-nginx \
  -v my-volume:/usr/share/nginx/html \
  nginx
```

Remove a volume:

```bash
docker volume rm my-volume
```

Remove unused volumes:

```bash
docker volume prune
```

---

## 10. Bind Mounts

Mount a host directory into a container:

```bash
docker run -d \
  --name my-nginx \
  -v $(pwd):/usr/share/nginx/html \
  nginx
```

Using the `--mount` syntax:

```bash
docker run -d \
  --name my-nginx \
  --mount type=bind,source="$(pwd)",target=/usr/share/nginx/html \
  nginx
```

Bind mounts are useful for development because changes on the host can be reflected inside the container.

---

## 11. Docker Compose

Start services:

```bash
docker compose up
```

Start in detached mode:

```bash
docker compose up -d
```

Build and start services:

```bash
docker compose up -d --build
```

List services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

Follow logs for a service:

```bash
docker compose logs -f service_name
```

Stop services:

```bash
docker compose stop
```

Start stopped services:

```bash
docker compose start
```

Restart services:

```bash
docker compose restart
```

Stop and remove containers and networks:

```bash
docker compose down
```

Remove containers, networks, and named volumes:

```bash
docker compose down -v
```

Run a command inside a service:

```bash
docker compose exec service_name sh
```

Build services:

```bash
docker compose build
```

---

## 12. Environment Variables

Pass an environment variable:

```bash
docker run -e APP_ENV=production nginx
```

Pass multiple variables:

```bash
docker run \
  -e APP_ENV=production \
  -e APP_PORT=3000 \
  nginx
```

Use an environment file:

```bash
docker run --env-file .env nginx
```

Display container environment variables:

```bash
docker exec container_name env
```

---

## 13. Resource Limits

Limit memory:

```bash
docker run -d \
  --memory="512m" \
  nginx
```

Limit CPU:

```bash
docker run -d \
  --cpus="1.5" \
  nginx
```

Limit memory and CPU:

```bash
docker run -d \
  --memory="512m" \
  --cpus="1.0" \
  nginx
```

Check resource usage:

```bash
docker stats
```

---

## 14. Docker Cleanup

Remove stopped containers:

```bash
docker container prune
```

Remove dangling images:

```bash
docker image prune
```

Remove all unused images:

```bash
docker image prune -a
```

Remove unused networks:

```bash
docker network prune
```

Remove unused volumes:

```bash
docker volume prune
```

Remove build cache:

```bash
docker builder prune
```

Remove unused Docker resources:

```bash
docker system prune
```

Remove unused resources and images:

```bash
docker system prune -a
```

Remove unused resources, images, and volumes:

```bash
docker system prune -a --volumes
```

**Warning:** Cleanup commands can remove data or resources you may need. Inspect containers, images, and volumes before deleting them.

---

## 15. Docker Troubleshooting

Check running containers:

```bash
docker ps
```

Check all containers:

```bash
docker ps -a
```

Check container logs:

```bash
docker logs container_name
```

Inspect container details:

```bash
docker inspect container_name
```

Check image details:

```bash
docker image inspect image_name
```

Check container resource usage:

```bash
docker stats
```

Check Docker disk usage:

```bash
docker system df
```

Check container exit code:

```bash
docker inspect container_name \
  --format='{{.State.ExitCode}}'
```

Check container IP address:

```bash
docker inspect container_name \
  --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
```

---

## 16. Common Docker Errors

### Error: Port is already allocated

Use another host port:

```bash
docker run -d -p 8081:80 nginx
```

### Error: No such container

Check container names:

```bash
docker ps -a
```

### Error: Image not found

Pull the image:

```bash
docker pull nginx
```

### Error: Permission denied on Docker socket

On Linux, check Docker service:

```bash
sudo systemctl status docker
```

For a command requiring administrative privileges:

```bash
sudo docker ps
```

Be cautious when adding users to the Docker group because Docker access can provide root-level control over the host.

---

## 17. Useful Docker Commands at a Glance

| Task | Command |
|---|---|
| List containers | `docker ps -a` |
| List images | `docker images` |
| Pull image | `docker pull nginx` |
| Build image | `docker build -t app .` |
| Run container | `docker run -d nginx` |
| Stop container | `docker stop container_name` |
| Remove container | `docker rm container_name` |
| View logs | `docker logs container_name` |
| Execute shell | `docker exec -it container_name sh` |
| List networks | `docker network ls` |
| List volumes | `docker volume ls` |
| Docker disk usage | `docker system df` |
| Docker cleanup | `docker system prune` |
| Compose start | `docker compose up -d` |
| Compose stop | `docker compose down` |

---

## 18. Docker Learning Roadmap

After completing these modules, continue practicing:

- Docker image optimization
- Multi-stage builds
- Docker security best practices
- Docker Compose applications
- Container networking
- Persistent storage
- CI/CD with Docker
- Container deployment on AWS
- Kubernetes fundamentals

---

## Final Summary

You have completed the Docker tutorial repository.

You learned:

- Docker installation and basic commands.
- Images and containers.
- Dockerfiles and image builds.
- Docker Hub and registries.
- Volumes and networking.
- Docker Compose.
- Environment variables.
- Logs and monitoring.
- Resource limits.
- Docker security.
- Multi-stage builds.
- Troubleshooting.
- Cleanup.
- Hands-on Docker projects.
- Docker command cheatsheet.

Keep this cheatsheet available as a quick reference while working on Docker projects and DevOps tasks.
