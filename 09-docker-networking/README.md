
# 09 — Docker Networking

## Overview

Docker networking allows containers to communicate with:

- Other containers
- The Docker host
- External networks
- Services running outside Docker

Docker provides different network drivers to support different communication requirements.

Example:

```text
             Internet
                |
             Host OS
                |
        Docker Network
          /         \
     Container A  Container B
```

Docker networking is commonly used for:

- Connecting frontend and backend containers
- Connecting applications to databases
- Publishing application ports
- Isolating application networks
- Supporting multi-container applications

---

## 1. Docker Network Drivers

Docker provides several network drivers.

| Driver | Description |
|---|---|
| bridge | Connects containers on a Docker host |
| host | Uses the host's network namespace |
| none | Disables normal container networking |
| overlay | Connects services across Docker hosts, commonly with Swarm |
| macvlan | Gives containers their own MAC address on a network |

---

## 2. Bridge Network

The bridge network is commonly used when running containers on a single Docker host.

Docker creates a default bridge network named:

```text
bridge
```

List networks:

```bash
docker network ls
```

Inspect the default bridge:

```bash
docker network inspect bridge
```

Run a container:

```bash
docker run -dit --name container1 ubuntu:24.04 bash
```

Run another container:

```bash
docker run -dit --name container2 ubuntu:24.04 bash
```

Both containers can communicate through the Docker host's default bridge network using IP addresses, subject to network and firewall configuration.

Important: The default bridge network does not provide the same automatic container-name DNS resolution as a user-defined bridge network.

For container-name-based communication, use a user-defined bridge network.

---

## 3. Create a Custom Bridge Network

Create a network:

```bash
docker network create mynetwork
```

List networks:

```bash
docker network ls
```

Inspect the network:

```bash
docker network inspect mynetwork
```

Run a container inside the network:

```bash
docker run -dit \
  --name app1 \
  --network mynetwork \
  ubuntu:24.04 \
  bash
```

Run another container:

```bash
docker run -dit \
  --name app2 \
  --network mynetwork \
  ubuntu:24.04 \
  bash
```

Both containers are connected to the same user-defined bridge network.

---

## 4. Container-to-Container Communication

Containers on the same user-defined bridge network can communicate using container names.

Example:

```text
mynetwork
   |
   |--- app1
   |
   |--- app2
```

Install a networking utility inside `app1`:

```bash
docker exec app1 bash -c "apt-get update && apt-get install -y curl"
```

Test name resolution:

```bash
docker exec app1 curl http://app2
```

This command works only if `app2` is running a web server that listens on the appropriate port.

For a simple DNS test, you can use:

```bash
docker exec app1 getent hosts app2
```

The name `app2` resolves to the container's IP address on the user-defined network.

---

## 5. Practical Example — Nginx and Client Container

Create a network:

```bash
docker network create webnet
```

Run an Nginx container:

```bash
docker run -d \
  --name webserver \
  --network webnet \
  nginx:alpine
```

Run a client container:

```bash
docker run --rm \
  --network webnet \
  alpine \
  wget -qO- http://webserver
```

The client accesses Nginx using its container name:

```text
http://webserver
```

No host port publishing is required for communication between containers on the same Docker network.

---

## 6. Publish Container Ports

Containers can listen on ports that are not directly accessible from outside the container.

Use `-p` to publish a container port to the host.

Syntax:

```bash
docker run -p HOST_PORT:CONTAINER_PORT IMAGE
```

Example:

```bash
docker run -d \
  --name nginx-demo \
  -p 8080:80 \
  nginx
```

Here:

- `8080` is the host port.
- `80` is the container port.

Access the application:

```text
http://localhost:8080
```

### Publish on a specific host IP

```bash
docker run -d \
  -p 127.0.0.1:8080:80 \
  nginx
```

This binds the published port to the host's loopback interface.

### Publish multiple ports

```bash
docker run -d \
  -p 8080:80 \
  -p 8443:443 \
  nginx
```

### Check published ports

```bash
docker ps
```

Example output:

```text
PORTS
0.0.0.0:8080->80/tcp
```

This indicates that host port 8080 is mapped to container port 80.

---

## 7. Host Network

The host network driver allows a container to share the host's network namespace.

Example on Linux:

```bash
docker run -d \
  --name nginx-host \
  --network host \
  nginx
```

In host networking mode:

- The container does not receive a separate network namespace in the usual way.
- The application uses the host's network interfaces.
- Port publishing with `-p` is unnecessary and ignored for host networking.

For example, if Nginx listens on port 80, it uses the host's port 80 directly.

Important: Host networking behavior and availability vary by operating system and Docker platform. Docker Desktop has additional limitations compared with native Linux Docker Engine.

---

## 8. None Network

The `none` network driver disables normal container networking.

Example:

```bash
docker run -dit \
  --name isolated-container \
  --network none \
  ubuntu:24.04 \
  bash
```

Inspect the container:

```bash
docker inspect isolated-container
```

This mode is useful when a container should have no ordinary network connectivity.

---

## 9. Overlay Network

An overlay network connects containers or services across multiple Docker hosts.

It is commonly used with Docker Swarm.

Example concept:

```text
Docker Host 1              Docker Host 2
-------------              -------------
Container A  <---------->  Container B
       \                    /
        \                  /
          Overlay Network
```

Create an overlay network in a Swarm:

```bash
docker swarm init
```

Create the network:

```bash
docker network create \
  --driver overlay \
  my-overlay
```

Overlay networks are useful for multi-host container communication.

---

## 10. Connect and Disconnect Containers

Connect an existing container to a network:

```bash
docker network connect mynetwork app1
```

Disconnect a container:

```bash
docker network disconnect mynetwork app1
```

Inspect network details:

```bash
docker network inspect mynetwork
```

This shows connected containers and network configuration.

---

## 11. Remove a Docker Network

List networks:

```bash
docker network ls
```

Remove a network:

```bash
docker network rm mynetwork
```

Docker will not remove a network while containers are still connected to it.

Disconnect or remove the containers first.

Remove unused networks:

```bash
docker network prune
```

Review the confirmation prompt before proceeding.

---

## 12. Common Networking Errors

### Error: Port is already allocated

Another process or container is already using the host port.

Check containers:

```bash
docker ps
```

Use another host port:

```bash
docker run -d -p 8081:80 nginx
```

### Error: Container cannot communicate with another container

Check:

- Both containers are running.
- Both containers are connected to the same network.
- The application is listening on the expected port.
- The correct container name is used.
- The application is not bound only to `127.0.0.1` inside the container.

Inspect the network:

```bash
docker network inspect mynetwork
```

### Error: Connection refused

Possible causes:

- The target application is not running.
- The application is listening on a different port.
- The application is bound to the wrong interface.
- The target container is still starting.

Check logs:

```bash
docker logs CONTAINER_NAME
```

### Error: Cannot resolve container name

Make sure the containers are connected to the same user-defined network.

The default bridge network does not provide the same automatic name-based DNS behavior as user-defined bridge networks.

---

## 13. Interview Questions

### Q1. What is Docker networking?

Docker networking allows containers to communicate with each other, the host, and external networks.

### Q2. What is the default Docker network driver?

The default network driver for ordinary standalone containers is bridge.

### Q3. What is a user-defined bridge network?

A custom bridge network created by the user. It provides automatic container-name DNS resolution between connected containers.

### Q4. What is the difference between the default bridge and a user-defined bridge?

User-defined bridge networks provide better isolation and automatic name-based container discovery.

### Q5. What is port mapping?

Port mapping publishes a container port to a host port.

Example:

```bash
docker run -p 8080:80 nginx
```

### Q6. Does `EXPOSE` publish a port?

No. `EXPOSE` documents the container port. `-p` publishes it to the host.

### Q7. What is host networking?

Host networking allows a container to share the host's network namespace.

### Q8. What is the none network?

A network mode that disables normal container networking.

### Q9. What is an overlay network?

An overlay network enables communication across multiple Docker hosts and is commonly used with Docker Swarm.

### Q10. How do containers communicate by name?

Connect them to the same user-defined bridge network and use the target container's name.

### Q11. How do you list Docker networks?

```bash
docker network ls
```

### Q12. How do you inspect a Docker network?

```bash
docker network inspect NETWORK_NAME
```

---

## Summary

- Docker networking enables communication between containers and external systems.
- Bridge networks are commonly used on a single Docker host.
- User-defined bridge networks support automatic container-name DNS resolution.
- `-p` publishes container ports to the host.
- Host networking shares the host's network namespace.
- The `none` network disables normal container networking.
- Overlay networks support multi-host communication.
- Containers can be connected to or disconnected from networks.
- Network inspection helps troubleshoot connectivity issues.

## Next Module

[10 — Docker Compose](../10-docker-compose/)
