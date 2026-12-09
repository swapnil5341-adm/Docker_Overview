
# 02 - Docker Basic Commands

## Table of Contents

- [Introduction](#introduction)
- [Docker Command Syntax](#docker-command-syntax)
- [Docker General Commands](#docker-general-commands)
- [Docker Container Commands](#docker-container-commands)
- [Run Containers](#run-containers)
- [Execute Commands Inside Containers](#execute-commands-inside-containers)
- [Container Logs](#container-logs)
- [Inspect Containers](#inspect-containers)
- [Copy Files](#copy-files)
- [Docker Command Shortcuts](#docker-command-shortcuts)
- [Practical Example](#practical-example)
- [Common Issues](#common-issues)
- [Interview Questions](#interview-questions)

---

## Introduction

Docker provides a command-line interface (CLI) to interact with
the Docker Engine.

Using Docker commands, we can:

- Download images
- Create and run containers
- Start and stop containers
- Execute commands inside containers
- View container logs
- Inspect container configuration
- Remove unused resources

This module covers frequently used Docker commands.

---

## Docker Command Syntax

General syntax:

```bash
docker [OPTIONS] COMMAND [ARGUMENTS]
```

Example:

```bash
docker ps
```

Here:

- `docker` - Docker CLI
- `ps` - Command to list containers

---

## Docker General Commands

### 1. Check Docker Version

```bash
docker --version
```

Displays the installed Docker CLI version.

### 2. Display Docker Client and Server Information

```bash
docker version
```

Displays Docker client and server versions.

### 3. Display Docker System Information

```bash
docker info
```

Displays information such as:

- Number of containers
- Number of images
- Storage driver
- Docker root directory
- CPU and memory information
- Docker Engine details

### 4. Display Docker Help

```bash
docker --help
```

Displays available Docker commands.

To get help for a specific command:

```bash
docker run --help
```

---

## Docker Container Commands

### 1. List Running Containers

```bash
docker ps
```

Displays only running containers.

### 2. List All Containers

```bash
docker ps -a
```

Displays running, stopped, and exited containers.

### 3. List Container IDs Only

```bash
docker ps -q
```

Displays only container IDs.

### 4. List All Container IDs

```bash
docker ps -aq
```

Displays IDs of all containers.

### 5. Start a Container

```bash
docker start container_name
```

Example:

```bash
docker start mycontainer
```

Starts an existing stopped container.

### 6. Stop a Container

```bash
docker stop container_name
```

Example:

```bash
docker stop mycontainer
```

Gracefully stops a running container.

### 7. Restart a Container

```bash
docker restart container_name
```

Example:

```bash
docker restart mycontainer
```

Stops and starts the container again.

### 8. Pause a Container

```bash
docker pause container_name
```

Temporarily freezes processes inside the container.

### 9. Unpause a Container

```bash
docker unpause container_name
```

Resumes the paused container.

### 10. Remove a Container

```bash
docker rm container_name
```

Removes a stopped container.

To remove a running container:

```bash
docker rm -f container_name
```

> Warning: `docker rm -f` forcibly stops and removes the container.

---

## Run Containers

### 1. Run a Container

```bash
docker run nginx
```

Docker will download the Nginx image if it is not available
locally, then create and start a container.

### 2. Run a Container in the Background

```bash
docker run -d nginx
```

The `-d` option runs the container in detached mode.

### 3. Run a Container with a Custom Name

```bash
docker run --name mynginx nginx
```

Assigns the name `mynginx` to the container.

### 4. Run a Container with Port Mapping

```bash
docker run -d -p 8080:80 --name mynginx nginx
```

Explanation:

| Option | Description |
|---|---|
| `-d` | Run in background |
| `-p` | Publish a port |
| `8080` | Host port |
| `80` | Container port |
| `--name` | Assign container name |

Access Nginx using:

```text
http://localhost:8080
```

For an EC2 instance, use:

```text
http://EC2_PUBLIC_IP:8080
```

Make sure the EC2 security group allows inbound traffic
on port 8080.

### 5. Run an Interactive Container

```bash
docker run -it ubuntu bash
```

Explanation:

- `-i` keeps standard input open
- `-t` allocates a terminal
- `bash` starts a Bash shell

Exit the container shell:

```bash
exit
```

### 6. Run a Temporary Container

```bash
docker run --rm hello-world
```

The `--rm` option automatically removes the container
after it exits.

### 7. Run a Container with Environment Variables

```bash
docker run -d \
  --name myapp \
  -e APP_ENV=development \
  nginx
```

Sets the environment variable `APP_ENV` inside the container.

---

## Execute Commands Inside Containers

The `docker exec` command executes a new process inside
an already running container.

### 1. Open a Shell Inside a Container

```bash
docker exec -it mynginx bash
```

If Bash is not available:

```bash
docker exec -it mynginx sh
```

### 2. Execute a Single Command

```bash
docker exec mynginx ls
```

Lists files inside the container's default working directory.

### 3. Execute a Command as Root

```bash
docker exec -u 0 mynginx whoami
```

Runs the command as user ID 0, which is root.

### 4. Execute a Command in a Specific Directory

```bash
docker exec -w /usr/share/nginx/html mynginx pwd
```

Runs the command from the specified working directory.

> Note: `docker exec` works only while the container's
> primary process is running.

---

## Container Logs

### 1. Display Container Logs

```bash
docker logs mynginx
```

Displays logs from the container's standard output and error.

### 2. Follow Logs in Real Time

```bash
docker logs -f mynginx
```

Continuously displays new log output.

### 3. Display the Last 50 Lines

```bash
docker logs --tail 50 mynginx
```

### 4. Display Logs with Timestamps

```bash
docker logs -t mynginx
```

### 5. Display Logs Since a Specific Time

```bash
docker logs --since 10m mynginx
```

Displays logs from the last 10 minutes.

---

## Inspect Containers

### 1. Inspect Container Configuration

```bash
docker inspect mynginx
```

Returns detailed information in JSON format.

### 2. Display Container IP Address

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mynginx
```

### 3. Display Container Name

```bash
docker inspect -f '{{.Name}}' mynginx
```

### 4. Display Container State

```bash
docker inspect -f '{{.State.Status}}' mynginx
```

Possible values include:

- running
- exited
- created
- paused

### 5. Display Container Processes

```bash
docker top mynginx
```

Displays processes running inside the container.

### 6. Display Resource Usage

```bash
docker stats
```

Displays live CPU, memory, network, and block I/O usage.

To display stats for a specific container:

```bash
docker stats mynginx
```

---

## Copy Files

### 1. Copy a File from Host to Container

```bash
docker cp index.html mynginx:/usr/share/nginx/html/
```

Copies the file from the host into the container.

### 2. Copy a File from Container to Host

```bash
docker cp mynginx:/etc/nginx/nginx.conf .
```

Copies the file from the container to the current directory.

### 3. Copy a Directory

```bash
docker cp ./website mynginx:/usr/share/nginx/html/
```

Copies a directory into the container.

---

## Docker Command Shortcuts

Docker supports shorthand commands and options.

| Command | Description |
|---|---|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker ps -q` | List container IDs |
| `docker images` | List local images |
| `docker pull nginx` | Download an image |
| `docker stop mynginx` | Stop a container |
| `docker start mynginx` | Start a container |
| `docker restart mynginx` | Restart a container |
| `docker rm mynginx` | Remove a container |
| `docker exec -it mynginx sh` | Open a shell |
| `docker logs -f mynginx` | Follow container logs |
| `docker inspect mynginx` | Inspect container details |
| `docker stats` | View resource usage |

---

## Practical Example

### Run an Nginx Container

Step 1: Pull the Nginx image.

```bash
docker pull nginx
```

Step 2: Run the container.

```bash
docker run -d \
  --name webserver \
  -p 8080:80 \
  nginx
```

Step 3: Verify the container.

```bash
docker ps
```

Step 4: Check the logs.

```bash
docker logs webserver
```

Step 5: Open a shell inside the container.

```bash
docker exec -it webserver sh
```

Step 6: Exit the container.

```bash
exit
```

Step 7: Stop the container.

```bash
docker stop webserver
```

Step 8: Remove the container.

```bash
docker rm webserver
```

---

## Common Issues

### 1. Container is Not Running

Check all containers:

```bash
docker ps -a
```

Check logs:

```bash
docker logs container_name
```

### 2. Container Name Already Exists

Error:

```text
Conflict. The container name is already in use
```

Remove the old container:

```bash
docker rm container_name
```

Or use a different container name.

### 3. Port Already in Use

Error:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Find the process using the port:

```bash
sudo lsof -i :8080
```

Alternatively, use another host port:

```bash
docker run -d -p 8081:80 nginx
```

### 4. Cannot Execute Command in Container

Check whether the container is running:

```bash
docker ps
```

If the container is stopped, start it:

```bash
docker start container_name
```

---

## Interview Questions

### 1. What is the difference between `docker run` and `docker start`?

`docker run` creates and starts a new container from an image.

`docker start` starts an existing stopped container.

### 2. What is the difference between `docker stop` and `docker kill`?

`docker stop` sends a termination signal and allows the process
to shut down gracefully before forcefully terminating it
after a timeout.

`docker kill` sends a signal directly, SIGKILL by default.

### 3. What is the difference between `docker exec` and `docker attach`?

`docker exec` starts a new process inside a running container.

`docker attach` connects to the container's existing primary
process streams.

### 4. What is the difference between `docker ps` and `docker ps -a`?

`docker ps` displays running containers.

`docker ps -a` displays all containers, including stopped ones.

### 5. What does the `-d` option do?

Runs a container in detached mode, in the background.

### 6. What is the purpose of `docker inspect`?

It displays detailed information about a Docker resource,
such as a container or image, in JSON format.

### 7. How do you check container logs?

```bash
docker logs container_name
```

To follow logs continuously:

```bash
docker logs -f container_name
```

### 8. How do you enter a running container?

```bash
docker exec -it container_name sh
```

Use `bash` if it is installed inside the container.

### 9. How do you check CPU and memory usage of containers?

```bash
docker stats
```

### 10. What happens when you remove a container?

The container is removed, but its image remains available.

Data stored only in the container's writable layer is lost
when the container is removed. Persistent data should be stored
using volumes or bind mounts.

---

## Next Module

Continue to:

[03 - Docker Images](../03-docker-images/)
</markdown>
