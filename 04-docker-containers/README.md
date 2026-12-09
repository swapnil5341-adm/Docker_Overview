
# 04 - Docker Containers

## Table of Contents

- [Introduction](#introduction)
- [What Is a Docker Container?](#what-is-a-docker-container)
- [Container Lifecycle](#container-lifecycle)
- [Container States](#container-states)
- [Create and Run Containers](#create-and-run-containers)
- [Container Port Mapping](#container-port-mapping)
- [Interactive and Detached Mode](#interactive-and-detached-mode)
- [Container Management Commands](#container-management-commands)
- [Restart Policies](#restart-policies)
- [Container Resource Usage](#container-resource-usage)
- [Practical Example](#practical-example)
- [Common Issues](#common-issues)
- [Interview Questions](#interview-questions)
- [Summary](#summary)

---

## Introduction

A Docker container is an isolated environment used to run
an application or process.

Containers are created from Docker images.

For example, we can use the Nginx image to create a container
that runs an Nginx web server.

Docker containers are commonly used to:

- Run applications
- Deploy microservices
- Host web servers
- Run databases
- Execute background jobs
- Build CI/CD environments

---

## What Is a Docker Container?

A container is an instance of a Docker image.

When a container is created, Docker adds a writable layer
on top of the image's read-only layers.

The container also receives runtime configuration such as:

- Container name
- Network configuration
- Port mappings
- Environment variables
- Resource limits
- Mounted volumes

Containers are isolated from one another, but they share
the host operating system's kernel.

---

## Container Lifecycle

A typical Docker container lifecycle:

```text
Image
  |
  v
Create Container
  |
  v
Start Container
  |
  v
Running
  |
  +---- Stop ----> Exited
  |                 |
  |                 +---- Start ----> Running
  |
  +---- Restart ---> Running
  |
  +---- Remove ----> Deleted
```

Important commands:

```bash
docker create nginx
docker start container_name
docker stop container_name
docker restart container_name
docker rm container_name
```

---

## Container States

Docker containers can have different states.

| State | Description |
|---|---|
| Created | Container has been created but not started |
| Running | Container's primary process is running |
| Paused | Container processes are paused |
| Restarting | Docker is restarting the container |
| Exited | Container's primary process has stopped |
| Dead | Container failed to be removed or is in an unrecoverable state |

Check container state:

```bash
docker ps -a
```

Display the state of a specific container:

```bash
docker inspect -f '{{.State.Status}}' mycontainer
```

---

## Create and Run Containers

### 1. Create a Container Without Starting It

```bash
docker create --name mynginx nginx
```

Creates a container but does not start it.

Check:

```bash
docker ps -a
```

### 2. Start an Existing Container

```bash
docker start mynginx
```

Starts the previously created container.

### 3. Run a Container

```bash
docker run nginx
```

Creates and starts a new container.

### 4. Run a Container with a Name

```bash
docker run -d --name webserver nginx
```

The `--name` option assigns a custom name.

### 5. Run a Container in the Background

```bash
docker run -d nginx
```

The `-d` option runs the container in detached mode.

### 6. Run a Container with a Custom Command

```bash
docker run ubuntu sleep 300
```

Starts an Ubuntu container and runs the `sleep` command
for 300 seconds.

The container exits when the command finishes.

### 7. Run a Container with a Specific Image Tag

```bash
docker run -d nginx:1.27
```

Creates a container using the specified image tag.

---

## Container Port Mapping

Containers have their own network namespace and can listen
on ports inside that namespace.

To access a containerized application from the host,
we can publish a container port.

### Port Mapping Syntax

```bash
docker run -d -p HOST_PORT:CONTAINER_PORT nginx
```

Example:

```bash
docker run -d \
  --name webserver \
  -p 8080:80 \
  nginx
```

Explanation:

- Host port: `8080`
- Container port: `80`

Access the application:

```text
http://localhost:8080
```

On an EC2 instance:

```text
http://EC2_PUBLIC_IP:8080
```

The EC2 security group must allow inbound traffic
on port 8080.

### Publish on a Specific Host IP

```bash
docker run -d -p 127.0.0.1:8080:80 nginx
```

This publishes the container port only on the host's
loopback interface.

It is useful when the application should be accessible
only from the host itself.

### Publish Multiple Ports

```bash
docker run -d \
  -p 8080:80 \
  -p 8443:443 \
  nginx
```

Publishes both HTTP and HTTPS container ports.

### Check Published Ports

```bash
docker ps
```

Example output:

```text
PORTS
0.0.0.0:8080->80/tcp
```

---

## Interactive and Detached Mode

### Interactive Mode

Interactive mode allows you to interact with a process
inside the container.

```bash
docker run -it ubuntu bash
```

Options:

- `-i` keeps standard input open
- `-t` allocates a terminal

Exit the container:

```bash
exit
```

### Detached Mode

Detached mode runs the container in the background.

```bash
docker run -d --name mynginx nginx
```

Check the container:

```bash
docker ps
```

View logs:

```bash
docker logs mynginx
```

### Attach to a Running Container

```bash
docker attach mycontainer
```

Connects to the container's primary process streams.

Use `Ctrl+P` followed by `Ctrl+Q` to detach from a
container without stopping it, when supported by the
Docker client.

### Execute a New Process

```bash
docker exec -it mycontainer sh
```

Starts a new shell process inside the running container.

---

## Container Management Commands

### List Running Containers

```bash
docker ps
```

### List All Containers

```bash
docker ps -a
```

### Stop a Container

```bash
docker stop mycontainer
```

### Forcefully Stop a Container

```bash
docker kill mycontainer
```

### Restart a Container

```bash
docker restart mycontainer
```

### Pause a Container

```bash
docker pause mycontainer
```

### Unpause a Container

```bash
docker unpause mycontainer
```

### Rename a Container

```bash
docker rename oldname newname
```

### Remove a Stopped Container

```bash
docker rm mycontainer
```

### Remove a Running Container

```bash
docker rm -f mycontainer
```

### Remove All Stopped Containers

```bash
docker container prune
```

> Warning: This removes all stopped containers.
> Review the command before running it.

---

## Restart Policies

Restart policies determine whether Docker should
automatically restart a container when it exits.

### 1. no

```bash
docker run -d --restart=no nginx
```

Do not automatically restart the container.

This is the default policy.

### 2. always

```bash
docker run -d --restart=always nginx
```

Docker always attempts to restart the container
when it stops.

### 3. unless-stopped

```bash
docker run -d --restart=unless-stopped nginx
```

Docker restarts the container unless it was explicitly
stopped by the user or Docker.

### 4. on-failure

```bash
docker run -d --restart=on-failure nginx
```

Restart the container when it exits with a non-zero
exit status.

### 5. on-failure with Retry Limit

```bash
docker run -d \
  --restart=on-failure:5 \
  nginx
```

Docker attempts to restart the container up to
five times after failures.

### Update Restart Policy

```bash
docker update --restart=unless-stopped mycontainer
```

Updates the restart policy of an existing container.

---

## Container Resource Usage

### 1. Display Container Resource Usage

```bash
docker stats
```

Displays live CPU, memory, network, and block I/O usage.

### 2. Display Processes Inside a Container

```bash
docker top mycontainer
```

Displays processes running inside the container.

### 3. Inspect Container Configuration

```bash
docker inspect mycontainer
```

Displays detailed container configuration.

### 4. Display Container Exit Code

```bash
docker inspect -f '{{.State.ExitCode}}' mycontainer
```

Displays the exit code of the container's primary process.

An exit code of `0` generally indicates successful completion.
A non-zero exit code usually indicates an error.

---

## Practical Example

### Deploy an Nginx Container

Step 1: Pull the image.

```bash
docker pull nginx
```

Step 2: Create and start the container.

```bash
docker run -d \
  --name mywebserver \
  -p 8080:80 \
  --restart=unless-stopped \
  nginx
```

Step 3: Verify the container.

```bash
docker ps
```

Step 4: Test the web server.

```bash
curl http://localhost:8080
```

Step 5: View container logs.

```bash
docker logs -f mywebserver
```

Step 6: Execute a command inside the container.

```bash
docker exec -it mywebserver sh
```

Step 7: Exit the shell.

```bash
exit
```

Step 8: Stop the container.

```bash
docker stop mywebserver
```

Step 9: Remove the container.

```bash
docker rm mywebserver
```

---

## Common Issues

### 1. Container Exits Immediately

Check all containers:

```bash
docker ps -a
```

Check logs:

```bash
docker logs container_name
```

A container stops when its primary process exits.

For example:

```bash
docker run ubuntu
```

The container may exit immediately because no long-running
command was provided.

### 2. Port Mapping Is Not Working

Check published ports:

```bash
docker ps
```

Inspect port configuration:

```bash
docker port container_name
```

Check whether the host port is already in use.

On Linux:

```bash
sudo ss -lntp
```

On an EC2 instance, verify the security group as well.

### 3. Container Name Conflict

Error:

```text
The container name is already in use
```

List containers:

```bash
docker ps -a
```

Remove the old container if it is no longer required:

```bash
docker rm container_name
```

### 4. Cannot Execute a Command

Check whether the container is running:

```bash
docker ps
```

If the container is stopped:

```bash
docker start container_name
```

Then execute:

```bash
docker exec -it container_name sh
```

### 5. Container Keeps Restarting

Check the container state:

```bash
docker ps -a
```

Check logs:

```bash
docker logs container_name
```

Inspect the restart policy:

```bash
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' container_name
```

---

## Interview Questions

### 1. What is a Docker container?

A container is an isolated runtime environment created
from a Docker image.

### 2. What is the difference between `docker create` and `docker run`?

`docker create` creates a container without starting it.

`docker run` creates and starts a container.

### 3. What is the difference between `docker stop` and `docker kill`?

`docker stop` attempts a graceful shutdown by sending
a termination signal and then forcefully terminates
the process after a timeout.

`docker kill` sends a signal directly, SIGKILL by default.

### 4. What is the difference between `docker exec` and `docker attach`?

`docker exec` starts a new process inside a running container.

`docker attach` connects to the existing primary process
streams of the container.

### 5. What is detached mode?

Detached mode runs a container in the background.

It is enabled using:

```bash
docker run -d nginx
```

### 6. What is port mapping?

Port mapping publishes a container port on a host port.

Example:

```bash
docker run -p 8080:80 nginx
```

Host port 8080 forwards traffic to container port 80.

### 7. What is a Docker restart policy?

A restart policy determines whether Docker automatically
restarts a container after it exits.

Common policies are:

- no
- always
- unless-stopped
- on-failure

### 8. What happens when a container is stopped?

The container's primary process stops, but the container
still exists and can be started again.

### 9. What happens when a container is removed?

The container is deleted.

Data stored only in its writable layer is lost.
Data stored in volumes remains unless the volume is
also explicitly removed.

### 10. How do you check why a container exited?

Use:

```bash
docker logs container_name
```

Check its exit code:

```bash
docker inspect -f '{{.State.ExitCode}}' container_name
```

### 11. Can a stopped container be restarted?

Yes.

```bash
docker start container_name
```

### 12. What is the difference between a container and a virtual machine?

A virtual machine runs its own guest operating system
and kernel.

A container shares the host operating system's kernel
while providing process and filesystem isolation.

---

## Summary

- A Docker container is an instance of a Docker image.
- `docker run` creates and starts a container.
- `docker create` creates a container without starting it.
- `docker start` starts an existing container.
- `docker stop` gracefully stops a container.
- `docker kill` sends a signal directly to the container.
- `docker rm` removes a container.
- `docker ps` lists running containers.
- `docker ps -a` lists all containers.
- `-d` runs a container in detached mode.
- `-it` is commonly used for interactive terminal access.
- `-p HOST_PORT:CONTAINER_PORT` publishes a container port.
- `docker exec` runs a new process inside a running container.
- `docker logs` displays container logs.
- Restart policies control automatic container restarts.
- Data in the container writable layer is not persistent
  after the container is removed.
- Use Docker volumes or bind mounts for persistent data.

---

## Next Module

Continue to:

[05 - Dockerfile](../05-dockerfile/)
</markdown>
