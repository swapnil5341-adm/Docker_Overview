
# 01 - Docker Installation

## Table of Contents

- [Introduction](#introduction)
- [Installation on Amazon Linux 2023](#installation-on-amazon-linux-2023)
- [Installation on Ubuntu](#installation-on-ubuntu)
- [Installation on macOS](#installation-on-macos)
- [Verify Docker Installation](#verify-docker-installation)
- [Common Installation Issues](#common-installation-issues)

## Introduction

Docker is a platform that allows you to package applications and their
dependencies into containers.

A container provides an isolated environment in which an application
can run consistently across different systems.

Docker can be installed on:

- Linux servers using Docker Engine
- macOS using Docker Desktop
- Windows using Docker Desktop

For Linux servers, Docker Engine is commonly used.

For macOS and Windows, Docker Desktop provides Docker Engine along
with the Docker CLI and other development tools.

---

## Installation on Amazon Linux 2023

These steps are suitable for an Amazon EC2 instance running
Amazon Linux 2023.

### Step 1: Connect to the EC2 instance

Connect to your instance using SSH.

```bash
ssh -i your-key.pem ec2-user@your-public-ip
```

### Step 2: Update the system

```bash
sudo dnf update -y
```

### Step 3: Install Docker

```bash
sudo dnf install docker -y
```

### Step 4: Start Docker

```bash
sudo systemctl start docker
```

### Step 5: Enable Docker at boot

```bash
sudo systemctl enable docker
```

### Step 6: Verify Docker service

```bash
sudo systemctl status docker
```

Expected status:

```text
Active: active (running)
```

### Step 7: Run Docker without sudo (Optional)

By default, Docker commands on Linux may require root privileges.

Add the current user to the Docker group:

```bash
sudo usermod -aG docker ec2-user
```

Log out and reconnect to the instance.

Then run:

```bash
docker ps
```

If the command works without sudo, the group permissions are active.

> Security note: Membership in the Docker group grants root-level
> privileges on the host. Add only trusted users to this group.

---

## Installation on Ubuntu

These steps install Docker Engine on Ubuntu using Docker's
convenience installation script.

For production systems, prefer the official Docker APT repository
installation method so that package versions and upgrades can be
managed through APT.

### Step 1: Update the system

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 2: Install Docker

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
```

Review the downloaded script before executing it.

Install Docker:

```bash
sudo sh get-docker.sh
```

### Step 3: Start and enable Docker

```bash
sudo systemctl enable --now docker
```

### Step 4: Verify Docker service

```bash
sudo systemctl status docker
```

### Step 5: Run Docker without sudo (Optional)

```bash
sudo usermod -aG docker $USER
```

Log out and log in again, then verify:

```bash
docker ps
```

> Warning: The convenience script is intended for development and
> testing environments. Use the official package repository
> instructions for production installations.

---

## Installation on macOS

On macOS, Docker Desktop is the recommended way to install Docker.

Docker Engine runs inside a lightweight Linux virtual machine
managed by Docker Desktop.

### Step 1: Download Docker Desktop

Visit:

https://docs.docker.com/desktop/setup/install/mac-install/

Download the installer for your Mac:

- Apple Silicon (M1, M2, M3, M4, etc.)
- Intel-based Mac

### Step 2: Install Docker Desktop

1. Open the downloaded `Docker.dmg` file.
2. Drag Docker into the Applications folder.
3. Open Docker from Applications.
4. Accept the Docker terms when prompted.
5. Wait until Docker Desktop finishes starting.

### Step 3: Verify Docker

Open Terminal and run:

```bash
docker version
```

Then check:

```bash
docker info
```

If Docker Desktop is running, these commands should return
Docker client and server information.

---

## Verify Docker Installation

Run the following commands after installation.

### Check Docker version

```bash
docker --version
```

### Check Docker client and server

```bash
docker version
```

### Check Docker system information

```bash
docker info
```

### Run the test container

```bash
docker run hello-world
```

Docker will:

1. Check whether the `hello-world` image exists locally.
2. Download the image if it is not available.
3. Create and start a container.
4. Display a confirmation message.
5. Exit the container.

If you see the message:

```text
Hello from Docker!
```

Docker is installed and working correctly.

---

## Common Installation Issues

### 1. Cannot connect to the Docker daemon

Error:

```text
Cannot connect to the Docker daemon
```

Check whether Docker is running:

```bash
sudo systemctl status docker
```

Start Docker if required:

```bash
sudo systemctl start docker
```

On macOS, make sure Docker Desktop is running.

### 2. Permission denied

Error:

```text
permission denied while trying to connect to the Docker daemon socket
```

Try running the command with sudo:

```bash
sudo docker ps
```

If you want to run Docker without sudo, add your Linux user
to the Docker group and reconnect to your session.

### 3. Docker command not found

Check whether Docker is installed:

```bash
which docker
```

Check the version:

```bash
docker --version
```

If the command is unavailable, verify the installation and
your system PATH.

### 4. Docker service is not starting

Check the service status:

```bash
sudo systemctl status docker
```

Check Docker service logs:

```bash
sudo journalctl -u docker --no-pager -n 50
```

---

## Installation Summary

| Command | Purpose |
|---|---|
| `docker --version` | Display Docker version |
| `docker version` | Display client and server versions |
| `docker info` | Display Docker system information |
| `docker run hello-world` | Test Docker installation |
| `sudo systemctl start docker` | Start Docker service |
| `sudo systemctl enable docker` | Enable Docker at boot |
| `sudo systemctl status docker` | Check Docker service status |

---

## Next Module

Continue to:

[02 - Docker Basic Commands](../02-docker-basic-commands/)
