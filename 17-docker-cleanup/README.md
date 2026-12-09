
# 17 — Docker Cleanup

Docker stores containers, images, networks, volumes, and build cache on the host system.

Over time, unused Docker resources can consume a significant amount of disk space. This module explains how to identify and remove unnecessary resources safely.

## 1. Check Docker Disk Usage

Check how much disk space Docker is using:

```bash
docker system df
```

Detailed output:

```bash
docker system df -v
```

Check overall Linux disk usage:

```bash
df -h
```

Example output:

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          10        3         2.5GB     1.8GB
Containers      5         2         500MB     300MB
Local Volumes   4         2         1GB       500MB
Build Cache     20        0         800MB     800MB
```

The reclaimable amount represents space Docker considers potentially removable.

## 2. Remove Stopped Containers

List all containers:

```bash
docker ps -a
```

Remove a specific container:

```bash
docker rm container_name
```

Example:

```bash
docker rm my-container
```

Remove all stopped containers:

```bash
docker container prune
```

Docker asks for confirmation before removing them.

Skip the confirmation prompt:

```bash
docker container prune -f
```

## 3. Remove Unused Images

List all images:

```bash
docker images
```

Remove a specific image:

```bash
docker rmi image_name
```

Example:

```bash
docker rmi nginx
```

Remove dangling images:

```bash
docker image prune
```

Remove all images not used by any container:

```bash
docker image prune -a
```

Be careful with `-a`: it may remove images you want to use again, requiring you to pull or build them again.

## 4. Remove Unused Networks

List Docker networks:

```bash
docker network ls
```

Remove a specific network:

```bash
docker network rm network_name
```

Remove unused networks:

```bash
docker network prune
```

Docker does not remove networks that are currently connected to containers.

## 5. Remove Unused Volumes

List Docker volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect volume_name
```

Remove a specific volume:

```bash
docker volume rm volume_name
```

Remove unused volumes:

```bash
docker volume prune
```

Remove all unused volumes, including named volumes:

```bash
docker volume prune -a
```

**Important:** Volumes may contain databases, application uploads, or other persistent data. Removing a volume can permanently delete that data.

Always inspect a volume before removing it.

## 6. Remove Docker Build Cache

Check Docker disk usage:

```bash
docker system df
```

Remove unused build cache:

```bash
docker builder prune
```

Remove all unused build cache:

```bash
docker builder prune -a
```

This may make future Docker builds slower because Docker will need to rebuild layers.

## 7. Docker System Prune

Remove unused containers, networks, dangling images, and build cache:

```bash
docker system prune
```

Remove all unused images as well:

```bash
docker system prune -a
```

Remove unused volumes too:

```bash
docker system prune -a --volumes
```

Skip confirmation:

```bash
docker system prune -a --volumes -f
```

**Warning:** The last command can remove unused images and volumes. Do not run it blindly on production servers.

## 8. Docker Compose Cleanup

List Compose services:

```bash
docker compose ps
```

Stop and remove containers and networks created by Compose:

```bash
docker compose down
```

Remove Compose containers, networks, and associated images:

```bash
docker compose down --rmi all
```

Remove Compose containers, networks, and named volumes:

```bash
docker compose down -v
```

**Warning:** `docker compose down -v` removes Compose-managed volumes. Database data stored in those volumes may be permanently deleted.

## 9. Safe Docker Cleanup Workflow

Follow this workflow before performing cleanup:

### Step 1: Check disk usage

```bash
docker system df
df -h
```

### Step 2: Identify stopped containers

```bash
docker ps -a
```

### Step 3: Remove stopped containers

```bash
docker container prune
```

### Step 4: Remove unused images

```bash
docker image prune
```

### Step 5: Remove unused networks

```bash
docker network prune
```

### Step 6: Check volumes carefully

```bash
docker volume ls
docker volume inspect volume_name
```

Remove a volume only if you are sure its data is no longer needed.

### Step 7: Verify disk usage

```bash
docker system df
df -h
```

## 10. Useful Cleanup Commands

| Command | Purpose |
|---|---|
| `docker system df` | Check Docker disk usage |
| `docker container prune` | Remove stopped containers |
| `docker image prune` | Remove dangling images |
| `docker image prune -a` | Remove unused images |
| `docker network prune` | Remove unused networks |
| `docker volume prune` | Remove unused volumes |
| `docker builder prune` | Remove build cache |
| `docker system prune` | Remove multiple unused resources |
| `docker system prune -a` | Remove unused resources and images |

## 11. Common Mistakes

### Removing a volume without checking its contents

Volumes can contain important application or database data.

Always inspect the volume before deleting it.

### Using `docker system prune -a` frequently

This may remove images that you need for future deployments.

Use it only when you understand which resources will be removed.

### Assuming `docker compose down` deletes database data

By default, Compose preserves named volumes.

To remove them, you must explicitly use:

```bash
docker compose down -v
```

### Cleaning production servers without checking

Before cleanup on a production server:

- Check running containers.
- Identify important images.
- Verify persistent volumes.
- Confirm backups exist.
- Avoid removing resources used by active applications.

## 12. Interview Questions

### Q1. How do you check Docker disk usage?

```bash
docker system df
```

### Q2. How do you remove all stopped containers?

```bash
docker container prune
```

### Q3. What is the difference between `docker image prune` and `docker image prune -a`?

`docker image prune` removes dangling images.

`docker image prune -a` removes all images not used by any container.

### Q4. Does `docker system prune` remove volumes?

No. By default, it does not remove volumes.

Use the `--volumes` option to include unused volumes.

### Q5. What is the risk of removing Docker volumes?

Volumes may contain persistent application data, such as database files. Removing them can cause permanent data loss.

### Q6. How do you remove Docker Compose volumes?

```bash
docker compose down -v
```

### Q7. How do you remove Docker build cache?

```bash
docker builder prune
```

## Summary

In this module, you learned:

- How to check Docker disk usage.
- How to remove stopped containers.
- How to remove unused images and networks.
- How to clean Docker volumes and build cache.
- How to use `docker system prune`.
- How to clean Docker Compose resources.
- How to perform Docker cleanup safely on production servers.

**Next Module:** [18 — Docker Projects](../18-docker-projects/README.md)
