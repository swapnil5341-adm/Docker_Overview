
# 13. Docker Resource Limits

Docker containers share the resources of the host machine.

Without resource constraints, a container may consume excessive CPU or memory and affect other applications running on the same host.

Docker allows you to configure resource limits such as:

- CPU usage
- Memory usage
- Memory reservation
- Swap usage
- Number of CPUs available

Resource limits are especially important when running multiple containers on a single server or EC2 instance.

---

## 1. Check Host Resources

Before configuring resource limits, check the available resources on the host.

### Check CPU information

```bash
nproc
```

Display detailed CPU information:

```bash
lscpu
```

### Check memory

```bash
free -h
```

### Check Docker container resource usage

```bash
docker stats
```

---

## 2. Set a Memory Limit

Use the `--memory` or `-m` option to limit the amount of memory a container can use.

Example:

```bash
docker run -d \
  --name memory-demo \
  --memory 256m \
  nginx
```

This limits the container's memory usage to approximately 256 MB.

Inspect the configured memory limit:

```bash
docker inspect \
  --format='{{.HostConfig.Memory}}' \
  memory-demo
```

Docker reports the value in bytes.

Remove the container:

```bash
docker rm -f memory-demo
```

---

## 3. Set a CPU Limit

Use the `--cpus` option to limit how much CPU time a container can use.

Example:

```bash
docker run -d \
  --name cpu-demo \
  --cpus 1.5 \
  nginx
```

This allows the container to use up to approximately 1.5 CPUs worth of processing time.

If the host has 4 CPUs, this container can use at most 1.5 CPUs worth of CPU time, subject to host scheduling.

Inspect the CPU limit:

```bash
docker inspect \
  --format='{{.HostConfig.NanoCpus}}' \
  cpu-demo
```

---

## 4. Limit CPU Usage with `--cpuset-cpus`

Use `--cpuset-cpus` to specify which CPU cores a container can run on.

Example:

```bash
docker run -d \
  --name cpuset-demo \
  --cpuset-cpus="0,1" \
  nginx
```

This allows the container to run on CPU cores 0 and 1.

You can specify a range:

```bash
docker run -d \
  --name cpuset-demo \
  --cpuset-cpus="0-2" \
  nginx
```

This restricts the container to CPU cores 0, 1, and 2.

Check the host CPU count:

```bash
nproc
```

Make sure the CPU IDs you specify are available on the host.

---

## 5. CPU Shares

Docker supports CPU shares using the `--cpu-shares` option.

Example:

```bash
docker run -d \
  --name cpu-shares-demo \
  --cpu-shares 512 \
  nginx
```

The default CPU shares value is 1024.

CPU shares are a relative CPU scheduling weight, not a hard CPU limit.

For example, if two containers are competing for CPU time:

| Container | CPU shares |
|---|---:|
| Container A | 1024 |
| Container B | 512 |

Container A has twice the relative CPU weight of Container B when both are competing for CPU resources.

If CPU resources are not fully utilized, both containers can use available CPU time beyond their relative share.

For a hard CPU limit, use `--cpus`.

---

## 6. Configure Memory Reservation

Use `--memory-reservation` to configure a soft memory reservation.

Example:

```bash
docker run -d \
  --name memory-reservation-demo \
  --memory 512m \
  --memory-reservation 256m \
  nginx
```

In this example:

- Hard memory limit: 512 MB
- Memory reservation: 256 MB

The reservation is a soft limit used by the system under memory pressure. It does not guarantee that the container will always receive 256 MB of memory.

The hard memory limit prevents the container from exceeding its configured memory maximum.

---

## 7. Configure Memory and Swap

Docker allows you to configure memory and swap usage.

Example:

```bash
docker run -d \
  --name memory-swap-demo \
  --memory 512m \
  --memory-swap 1g \
  nginx
```

In this configuration:

- Memory limit: 512 MB
- Total memory plus swap limit: 1 GB
- Additional swap allowance: approximately 512 MB

The `--memory-swap` value represents the combined memory and swap limit, not just the swap amount.

If you set:

```bash
--memory 512m --memory-swap 512m
```

The container has no additional swap allowance beyond its memory limit.

Swap behavior depends on host configuration and whether swap is available.

---

## 8. Monitor Resource Usage

Use `docker stats` to monitor resource consumption.

```bash
docker stats
```

Monitor a specific container:

```bash
docker stats memory-demo
```

Display a single snapshot:

```bash
docker stats --no-stream
```

Example output:

```text
CONTAINER ID   NAME          CPU %   MEM USAGE / LIMIT
abc123         memory-demo  0.20%   45MiB / 256MiB
```

The memory usage and limit columns help identify whether a container is approaching its memory limit.

---

## 9. Inspect Resource Limits

Use `docker inspect` to check configured limits.

### Check memory limit

```bash
docker inspect \
  --format='{{.HostConfig.Memory}}' \
  <container_name>
```

### Check CPU quota

```bash
docker inspect \
  --format='{{.HostConfig.NanoCpus}}' \
  <container_name>
```

### Check CPU shares

```bash
docker inspect \
  --format='{{.HostConfig.CpuShares}}' \
  <container_name>
```

### Check CPU affinity

```bash
docker inspect \
  --format='{{.HostConfig.CpusetCpus}}' \
  <container_name>
```

---

## 10. Resource Limits in Docker Compose

Docker Compose supports resource configuration for services.

Example `compose.yaml`:

```yaml
services:
  web:
    image: nginx
    container_name: compose-resource-demo
    ports:
      - "8080:80"
    cpus: 1.0
    mem_limit: 256m
    mem_reservation: 128m
```

Start the service:

```bash
docker compose up -d
```

Check resource usage:

```bash
docker stats compose-resource-demo
```

Inspect the configuration:

```bash
docker compose config
```

For ordinary local Docker Compose usage, options such as `cpus`, `mem_limit`, and `mem_reservation` configure container resource constraints.

Note: The `deploy.resources` section has historically been associated with Docker Swarm. Support for deploy settings varies by Compose implementation and version. For local Compose containers, use service-level resource options such as `cpus` and `mem_limit` when applicable.

---

## 11. Practical Example: Run a Container with Limits

Run Nginx with CPU and memory limits:

```bash
docker run -d \
  --name limited-nginx \
  --cpus 0.5 \
  --memory 128m \
  --memory-reservation 64m \
  -p 8080:80 \
  nginx
```

Check the container:

```bash
docker ps
```

Monitor it:

```bash
docker stats limited-nginx
```

Generate traffic:

```bash
curl http://localhost:8080
```

Inspect the limits:

```bash
docker inspect \
  --format='Memory: {{.HostConfig.Memory}} bytes' \
  limited-nginx
```

Remove the container:

```bash
docker rm -f limited-nginx
```

---

## 12. What Happens When a Container Exceeds Its Memory Limit?

When a container exceeds its memory limit, the Linux kernel may invoke the Out-Of-Memory (OOM) killer.

The OOM killer may terminate one or more processes to protect the host from running out of memory.

Check whether a container was OOM-killed:

```bash
docker inspect \
  --format='OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}' \
  <container_name>
```

Example output:

```text
OOMKilled=true ExitCode=137
```

Exit code 137 commonly indicates that a process received `SIGKILL`. It can occur due to an OOM event, but exit code 137 alone does not prove that the container was OOM-killed.

Check the `OOMKilled` field for additional confirmation.

---

## 13. Common Troubleshooting

### Container is using too much CPU

Check:

```bash
docker stats
```

Set a CPU limit:

```bash
docker update --cpus 1.0 <container_name>
```

### Container is using too much memory

Check:

```bash
docker stats
```

Set a memory limit on an existing container:

```bash
docker update --memory 512m <container_name>
```

### Container was OOM-killed

Inspect its state:

```bash
docker inspect \
  --format='{{.State.OOMKilled}}' \
  <container_name>
```

Review application logs:

```bash
docker logs --tail 100 <container_name>
```

Consider increasing the memory limit or investigating memory leaks.

### Resource limit is not reflected

Inspect the container configuration:

```bash
docker inspect <container_name>
```

For Compose services, verify the configuration:

```bash
docker compose config
```

If you change the Compose file, recreate the container:

```bash
docker compose up -d --force-recreate
```

---

## 14. Interview Questions

1. Why are resource limits important in Docker?
2. How do you limit memory usage of a container?
3. How do you limit CPU usage of a container?
4. What is the difference between `--cpus` and `--cpu-shares`?
5. What is the purpose of `--cpuset-cpus`?
6. What is the difference between memory limit and memory reservation?
7. What does the `--memory-swap` option configure?
8. What happens when a container exceeds its memory limit?
9. How do you check whether a container was OOM-killed?
10. How do you monitor CPU and memory usage in Docker?
11. How can you update resource limits on an existing container?
12. How do you configure resource limits in Docker Compose?

---

## Summary

- Containers share resources with the host machine.
- Use `--memory` to set a hard memory limit.
- Use `--cpus` to set a CPU usage limit.
- Use `--cpuset-cpus` to restrict a container to specific CPU cores.
- Use `--cpu-shares` for relative CPU scheduling weight.
- Use `--memory-reservation` for a soft memory reservation.
- Use `--memory-swap` to configure the combined memory and swap limit.
- Use `docker stats` to monitor resource usage.
- Use `docker inspect` to check configured limits.
- Monitor OOM events to troubleshoot memory-related container failures.

---

## Next Module

[14. Docker Security](../14-docker-security/README.md)
