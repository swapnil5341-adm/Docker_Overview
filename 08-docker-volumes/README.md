
# 08 — Docker Volumes

## Overview

Docker containers are designed to be disposable. When a container is removed, data stored only in its writable container layer is removed with it.

Docker volumes provide a way to persist data independently of a container's lifecycle.

Example:

```text
Container
   |
   | Mount
   v
Docker Volume
   |
   v
Persistent Data
```

Volumes are commonly used for:

- Database data
- Application uploads
- Website content
- Shared files between containers
- Persistent application state

---

## 1. Why Do We Need Docker Volumes?

Suppose you run a MySQL container:

```bash
docker run -d --name mysql-db mysql
```

The database stores its data inside the container's filesystem.

If you remove the container:

```bash
docker rm -f mysql-db
```

The data stored in that container's writable layer is removed.

To keep the data even after removing the container, use a volume.

---

## 2. Types of Docker Storage

Docker commonly uses three types of storage:

| Storage Type | Description |
|---|---|
| Docker volume | Managed by Docker |
| Bind mount | Maps a host path into a container |
| tmpfs mount | Stores data in memory on supported Linux systems |

### Docker Volume

Docker manages the volume's storage location.

Example:

```bash
docker volume create mydata
```

### Bind Mount

You specify a file or directory on the host machine.

Example:

```bash
docker run -v /host/data:/container/data nginx
```

### tmpfs Mount

Stores data in memory rather than persistent disk storage.

Example:

```bash
docker run --tmpfs /tmp nginx
```

Data stored in tmpfs is temporary and is lost when the container stops or is removed.

---

## 3. Create a Docker Volume

Create a named volume:

```bash
docker volume create mydata
```

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect mydata
```

Docker manages the volume's actual storage location.

On a typical Linux Docker Engine installation, volumes are stored under:

```text
/var/lib/docker/volumes/
```

The exact location can vary depending on the Docker configuration and storage setup.

---

## 4. Attach a Volume to a Container

Syntax:

```bash
docker run -v VOLUME_NAME:CONTAINER_PATH IMAGE
```

Example:

```bash
docker run -d \
  --name nginx-container \
  -v mydata:/usr/share/nginx/html \
  nginx
```

Here:

- `mydata` is the Docker volume.
- `/usr/share/nginx/html` is the path inside the container.
- `nginx` is the image.

The volume is mounted inside the container at the specified path.

You can also use the `--mount` syntax:

```bash
docker run -d \
  --name nginx-container \
  --mount source=mydata,target=/usr/share/nginx/html \
  nginx
```

The `--mount` syntax is generally more explicit and easier to read.

---

## 5. Test Volume Persistence

Create a volume:

```bash
docker volume create testdata
```

Run a container with the volume:

```bash
docker run -it \
  --name volume-test \
  -v testdata:/data \
  ubuntu:24.04 \
  bash
```

Inside the container, create a file:

```bash
echo "Docker volume persistence test" > /data/test.txt
```

Exit the container:

```bash
exit
```

Remove the container:

```bash
docker rm volume-test
```

Create another container using the same volume:

```bash
docker run -it \
  --name volume-test-2 \
  -v testdata:/data \
  ubuntu:24.04 \
  bash
```

Read the file:

```bash
cat /data/test.txt
```

The file still exists because it was stored in the Docker volume, not only in the original container.

---

## 6. Bind Mounts

A bind mount maps a specific host directory or file into a container.

Syntax:

```bash
docker run -v HOST_PATH:CONTAINER_PATH IMAGE
```

Example:

```bash
docker run -d \
  --name nginx-bind \
  -p 8080:80 \
  -v "$PWD/html:/usr/share/nginx/html" \
  nginx
```

Here:

- `$PWD/html` is the directory on the host.
- `/usr/share/nginx/html` is the directory inside the container.

Create the host directory and file:

```bash
mkdir -p html

echo "<h1>Hello from bind mount</h1>" > html/index.html
```

Open:

```text
http://localhost:8080
```

When you modify the file on the host, the changes are available inside the container through the bind mount.

Bind mounts are useful for:

- Local development
- Editing application code
- Sharing configuration files
- Accessing host files from containers

---

## 7. Named Volume vs Bind Mount

| Named Volume | Bind Mount |
|---|---|
| Managed by Docker | Uses a specified host path |
| Does not require choosing a host directory | Requires a host file or directory path |
| Useful for persistent application data | Useful for development and host-file access |
| Docker manages its storage location | User controls the host location |

Example named volume:

```bash
docker run -v mydata:/data ubuntu:24.04
```

Example bind mount:

```bash
docker run -v "$PWD/data:/data" ubuntu:24.04
```

---

## 8. Read-Only Mounts

A mount can be made read-only inside the container.

Example:

```bash
docker run -d \
  --name nginx-readonly \
  -v "$PWD/html:/usr/share/nginx/html:ro" \
  nginx
```

The `ro` option prevents the container from writing to the mounted directory.

Using `--mount`:

```bash
docker run -d \
  --name nginx-readonly \
  --mount type=bind,source="$PWD/html",target=/usr/share/nginx/html,readonly \
  nginx
```

Read-only mounts are useful when a container only needs to read configuration or static files.

---

## 9. Docker Volume Management

### List volumes

```bash
docker volume ls
```

### Inspect a volume

```bash
docker volume inspect mydata
```

### Remove a volume

```bash
docker volume rm mydata
```

A volume generally cannot be removed while it is in use by a container.

### Remove unused volumes

```bash
docker volume prune
```

This removes unused local volumes. Review the command's confirmation prompt before proceeding.

---

## 10. MySQL Container with a Volume

Create a volume:

```bash
docker volume create mysql-data
```

Run MySQL with persistent storage:

```bash
docker run -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=examplepassword \
  -e MYSQL_DATABASE=appdb \
  -v mysql-data:/var/lib/mysql \
  mysql:8
```

The MySQL data directory is mounted to the named volume.

Important: This password is only an example. Do not use a weak or hardcoded password in production. Use an appropriate secrets-management method.

Check the container:

```bash
docker ps
```

Check logs:

```bash
docker logs mysql-db
```

Remove the container:

```bash
docker rm -f mysql-db
```

The named volume remains unless you explicitly remove it.

Create a new MySQL container using the same volume to access the persisted database files.

---

## 11. Volume Backup and Restore

Docker volumes can be backed up by using a temporary container.

### Backup a volume

Create a volume:

```bash
docker volume create backupdata
```

Create some data:

```bash
docker run --rm \
  -v backupdata:/data \
  ubuntu:24.04 \
  bash -c "echo 'Backup test' > /data/test.txt"
```

Create a backup archive in the current host directory:

```bash
docker run --rm \
  -v backupdata:/data:ro \
  -v "$PWD:/backup" \
  ubuntu:24.04 \
  tar -czf /backup/backupdata.tar.gz -C /data .
```

The backup file will be:

```text
backupdata.tar.gz
```

### Restore a volume

Create a new volume:

```bash
docker volume create restoreddata
```

Restore the archive:

```bash
docker run --rm \
  -v restoreddata:/data \
  -v "$PWD:/backup:ro" \
  ubuntu:24.04 \
  tar -xzf /backup/backupdata.tar.gz -C /data
```

Verify:

```bash
docker run --rm \
  -v restoreddata:/data \
  ubuntu:24.04 \
  cat /data/test.txt
```

For databases, use database-aware backup methods when appropriate. Copying database files while the database is actively writing may produce an inconsistent backup.

---

## 12. Common Volume Errors

### Error: Volume is in use

A container is using the volume.

Check containers:

```bash
docker ps -a
```

Stop and remove the container if it is no longer needed:

```bash
docker stop CONTAINER_NAME
docker rm CONTAINER_NAME
```

Then remove the volume:

```bash
docker volume rm VOLUME_NAME
```

### Error: Permission denied

The container process may not have permission to read or write the mounted directory.

Check:

- Host directory permissions
- Container user ID
- Ownership of files
- Read-only mount settings

### Error: Data is missing

Check whether:

- The correct volume was mounted
- The container path is correct
- The application is writing to the mounted path
- A different volume was accidentally created

Inspect the volume:

```bash
docker volume inspect VOLUME_NAME
```

---

## 13. Interview Questions

### Q1. What is a Docker volume?

A Docker volume is storage managed by Docker that can persist data independently of a container.

### Q2. Why do we need volumes?

Volumes help preserve application data when containers are removed or recreated.

### Q3. What are the main types of Docker mounts?

Docker volumes, bind mounts, and tmpfs mounts.

### Q4. What is the difference between a named volume and a bind mount?

A named volume is managed by Docker. A bind mount maps a specific host path into a container.

### Q5. Does removing a container remove its named volume?

Usually no. Named volumes persist independently unless explicitly removed.

### Q6. What is a bind mount?

A bind mount maps a file or directory from the host into a container.

### Q7. What is a read-only mount?

A mount that allows the container to read the mounted data but not modify it.

### Q8. What is tmpfs?

A temporary in-memory mount available on supported Linux systems.

### Q9. How do you list Docker volumes?

```bash
docker volume ls
```

### Q10. How do you remove an unused volume?

```bash
docker volume prune
```

### Q11. Where are Docker volumes stored?

Docker manages their storage location. On a typical Linux Docker Engine, they are under `/var/lib/docker/volumes/`.

### Q12. Can multiple containers use the same volume?

Yes. Multiple containers can mount the same volume. However, applications must handle concurrent access safely.

---

## Summary

- Containers are disposable, but application data often needs to persist.
- Docker volumes store data independently of containers.
- Named volumes are managed by Docker.
- Bind mounts map host paths into containers.
- tmpfs mounts store temporary data in memory.
- Use read-only mounts when containers should not modify data.
- Volumes can be inspected, backed up, restored, and removed.
- Database backups should use appropriate consistency-aware methods.

## Next Module

[09 — Docker Networking](../09-docker-networking/)
