
# 11. Docker Environment Variables

Environment variables are used to configure applications running inside containers without changing the application code or rebuilding the Docker image for every configuration change.

They are commonly used for:

- Application environment (development, staging, production)
- Application ports
- Database hostnames and ports
- Feature flags
- Application configuration

> Important: Environment variables are configuration values. Do not treat them as a secure storage mechanism for passwords or API keys.

---

## 1. View Environment Variables Inside a Container

Run an Alpine container and display its environment:

```bash
docker run --rm alpine:3.20 env
```

Display a specific variable:

```bash
docker run --rm alpine:3.20 sh -c 'echo $PATH'
```

You can also inspect environment variables in a running container:

```bash
docker exec <container_name> printenv
```

For example:

```bash
docker exec mycontainer printenv
```

---

## 2. Pass Environment Variables Using `-e`

Use the `-e` or `--env` option with `docker run`.

```bash
docker run -d \
  --name env-demo \
  -e APP_ENV=development \
  alpine:3.20 \
  sleep 3600
```

Check the variable:

```bash
docker exec env-demo printenv APP_ENV
```

Output:

```text
development
```

Pass multiple environment variables:

```bash
docker run -d \
  --name env-demo \
  -e APP_ENV=production \
  -e APP_PORT=8080 \
  -e LOG_LEVEL=info \
  alpine:3.20 \
  sleep 3600
```

Verify:

```bash
docker exec env-demo printenv APP_ENV
docker exec env-demo printenv APP_PORT
docker exec env-demo printenv LOG_LEVEL
```

Remove the container:

```bash
docker rm -f env-demo
```

---

## 3. Use an Environment File

Instead of passing multiple variables directly in the command, store them in a file.

Create a file named `.env`:

```bash
nano .env
```

Add:

```env
APP_ENV=development
APP_PORT=3000
LOG_LEVEL=debug
```

Run a container using the file:

```bash
docker run -d \
  --name env-demo \
  --env-file .env \
  alpine:3.20 \
  sleep 3600
```

Check the variables:

```bash
docker exec env-demo printenv APP_ENV
docker exec env-demo printenv APP_PORT
```

The `--env-file` option loads variables from the specified file into the container.

---

## 4. ENV Instruction in a Dockerfile

The `ENV` instruction defines environment variables in the image.

Example Dockerfile:

```dockerfile
FROM alpine:3.20

ENV APP_ENV=production
ENV APP_PORT=8080

CMD ["sh", "-c", "echo Application: $APP_ENV && echo Port: $APP_PORT"]
```

Build the image:

```bash
docker build -t env-image .
```

Run the container:

```bash
docker run --rm env-image
```

Output:

```text
Application: production
Port: 8080
```

Override the image's default environment variable:

```bash
docker run --rm \
  -e APP_ENV=staging \
  env-image
```

Output:

```text
Application: staging
Port: 8080
```

The value passed through `-e` takes precedence over the value defined by `ENV` in the image.

### Important

`ENV` values are available to containers created from the image. Avoid placing passwords, API keys, or other secrets in Dockerfile `ENV` instructions because these values can be exposed through image inspection and container configuration.

---

## 5. ARG vs ENV

Docker provides two instructions for defining variables in a Dockerfile: `ARG` and `ENV`.

| Feature | ARG | ENV |
|---|---|---|
| Purpose | Build-time variable | Image/container environment |
| Available during build | Yes | Yes |
| Available by default when container runs | No | Yes |
| Can be passed during build | `--build-arg` | Not directly |
| Typical use | Build configuration | Application configuration |

### Example using ARG

Dockerfile:

```dockerfile
FROM alpine:3.20

ARG BUILD_VERSION=1.0

RUN echo "Building version: $BUILD_VERSION"

CMD ["sh", "-c", "echo Container started"]
```

Build the image:

```bash
docker build \
  --build-arg BUILD_VERSION=2.0 \
  -t arg-image .
```

The build output will include:

```text
Building version: 2.0
```

`ARG` is primarily for build-time configuration. It is not automatically available as a runtime environment variable.

Do not use `ARG` for secrets. Build arguments may be exposed through build metadata, history, or other build artifacts. Use proper secret handling mechanisms for sensitive build data.

---

## 6. Environment Variables in Docker Compose

Docker Compose supports environment variables through the `environment` and `env_file` options.

Create a file named `compose.yaml`:

```yaml
services:
  app:
    image: alpine:3.20
    container_name: compose-env-demo
    command: ["sh", "-c", "echo APP_ENV=$$APP_ENV && echo APP_PORT=$$APP_PORT && sleep 3600"]
    environment:
      APP_ENV: development
      APP_PORT: "3000"
```

Start the service:

```bash
docker compose up -d
```

View the output:

```bash
docker compose logs app
```

Output:

```text
APP_ENV=development
APP_PORT=3000
```

The `$$` syntax escapes the dollar sign so that Compose passes the variable reference to the container's shell.

---

## 7. Use a `.env` File with Docker Compose

Create a `.env` file in the same directory as `compose.yaml`:

```env
APP_ENV=production
APP_PORT=8080
```

Update `compose.yaml`:

```yaml
services:
  app:
    image: alpine:3.20
    container_name: compose-env-demo
    command: ["sh", "-c", "echo APP_ENV=$$APP_ENV && echo APP_PORT=$$APP_PORT && sleep 3600"]
    environment:
      APP_ENV: ${APP_ENV:-development}
      APP_PORT: ${APP_PORT:-3000}
```

Start the application:

```bash
docker compose up -d
```

Check the output:

```bash
docker compose logs app
```

Expected output:

```text
APP_ENV=production
APP_PORT=8080
```

### Compose variable interpolation

Compose automatically reads a project `.env` file for variable interpolation.

Examples:

```yaml
environment:
  APP_ENV: ${APP_ENV}
```

Use a default value:

```yaml
environment:
  APP_ENV: ${APP_ENV:-development}
```

Require a variable to be set:

```yaml
environment:
  DB_HOST: ${DB_HOST:?DB_HOST must be set}
```

If the required variable is missing, Compose reports an error.

> Important: Compose automatically reads `.env` for interpolation, but it does not automatically inject every variable from that file into every container. Reference the variables under `environment` or use `env_file`.

---

## 8. Use `env_file` in Docker Compose

You can load variables directly into a service using `env_file`.

Example `.env`:

```env
APP_ENV=production
APP_PORT=8080
```

Example `compose.yaml`:

```yaml
services:
  app:
    image: alpine:3.20
    container_name: env-file-demo
    env_file:
      - .env
    command: ["sh", "-c", "printenv APP_ENV && printenv APP_PORT && sleep 3600"]
```

Start the container:

```bash
docker compose up -d
```

Check the output:

```bash
docker compose logs app
```

The variables from `.env` are passed into the container through `env_file`.

---

## 9. Inspect Environment Variables

### Using docker exec

```bash
docker exec <container_name> printenv
```

View one variable:

```bash
docker exec <container_name> printenv APP_ENV
```

### Using docker inspect

```bash
docker inspect <container_name>
```

Display only environment variables:

```bash
docker inspect \
  --format='{{range .Config.Env}}{{println .}}{{end}}' \
  <container_name>
```

Be careful when using `docker inspect` because environment variables may contain sensitive values.

---

## 10. Environment Variables and Secrets

Environment variables are useful for application configuration, but they are not ideal for storing sensitive information in production.

Avoid:

- Hardcoding passwords in Dockerfiles
- Committing `.env` files containing secrets to Git
- Passing sensitive values in shell commands that may be saved in shell history
- Printing secrets in application logs
- Baking secrets into Docker images

For production environments, consider:

- Docker or Compose secrets where supported by the deployment setup
- AWS Secrets Manager
- AWS Systems Manager Parameter Store
- A dedicated secrets management platform

Create a `.gitignore` file:

```gitignore
.env
.env.*
!.env.example
```

Create `.env.example` with placeholder values:

```env
APP_ENV=development
APP_PORT=3000
DB_HOST=localhost
DB_USER=example_user
DB_PASSWORD=replace_me
```

Commit `.env.example`, but keep the actual `.env` file out of Git.

---

## 11. Common Errors

### Variable is empty inside the container

Check whether the variable was passed:

```bash
docker exec <container_name> printenv APP_ENV
```

If it is missing, verify the `-e`, `--env-file`, `environment`, or `env_file` configuration.

### Compose variable is not substituted

Check whether the `.env` file is in the expected project directory.

You can inspect the resolved Compose configuration:

```bash
docker compose config
```

Remember that Compose interpolation and container environment variables are related but not identical.

### Incorrect YAML formatting

Correct:

```yaml
environment:
  APP_ENV: production
  APP_PORT: "8080"
```

Also valid:

```yaml
environment:
  - APP_ENV=production
  - APP_PORT=8080
```

### Changes to the environment are not reflected

Recreate the container after changing its configuration:

```bash
docker compose up -d --force-recreate
```

For a container created with `docker run`, remove and recreate it with the updated environment variables.

---

## 12. Interview Questions

1. What are environment variables in Docker?
2. How do you pass an environment variable using `docker run`?
3. What is the difference between `ARG` and `ENV`?
4. How do you pass build arguments during `docker build`?
5. How do you load variables from a file using Docker CLI?
6. What is the difference between Compose `environment` and `env_file`?
7. Does Docker Compose automatically pass every variable from `.env` into a container?
8. How do you override an `ENV` value defined in a Dockerfile?
9. Why should secrets not be stored in Dockerfile `ENV` or `ARG`?
10. How can you inspect environment variables inside a running container?

---

## Summary

- Use `-e` to pass variables through `docker run`.
- Use `--env-file` to load variables from a file with Docker CLI.
- Use `ENV` to define image defaults that are available at runtime.
- Use `ARG` for build-time configuration.
- Use Compose `environment` to explicitly set container variables.
- Use Compose `env_file` to load variables into a service.
- Compose `.env` supports variable interpolation but does not automatically inject all values into containers.
- Keep secrets out of images, Git repositories, and logs.

---

## Next Module

[12. Docker Logs and Monitoring](../12-docker-logs-and-monitoring/README.md)
