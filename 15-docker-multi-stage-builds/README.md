
# 15. Docker Multi-Stage Builds

Docker multi-stage builds allow you to use multiple `FROM` instructions in a single Dockerfile.

Each `FROM` instruction starts a new build stage.

You can use one stage to compile or build your application and another stage to run it.

This helps create:

- Smaller Docker images
- Cleaner production images
- Reduced attack surface
- Better separation between build and runtime dependencies
- More efficient container deployments

---

## 1. What Is a Multi-Stage Build?

Consider an application written in Go.

To build the application, you need:

- Go compiler
- Go build tools
- Source code
- Dependencies

But to run the compiled application, you may only need the executable.

Without multi-stage builds, the final image may contain the compiler, source code, and other unnecessary build files.

With multi-stage builds:

```text
Build Stage
    |
    | Compile application
    v
Compiled Binary
    |
    | Copy binary
    v
Runtime Stage
    |
    v
Final Docker Image
```

The final image contains only the files copied from the build stage and the files installed or created in the runtime stage.

---

## 2. Basic Multi-Stage Dockerfile

Example:

```dockerfile
FROM golang:1.23 AS builder

WORKDIR /app

COPY . .

RUN go build -o app .

FROM alpine:3.20 AS runtime

WORKDIR /app

COPY --from=builder /app/app .

CMD ["./app"]
```

Explanation:

| Instruction | Purpose |
|---|---|
| `FROM golang:1.23 AS builder` | Starts the build stage |
| `WORKDIR /app` | Sets the working directory |
| `COPY . .` | Copies source code |
| `RUN go build` | Compiles the application |
| `FROM alpine:3.20 AS runtime` | Starts the runtime stage |
| `COPY --from=builder` | Copies the compiled binary from the builder stage |
| `CMD` | Runs the application |

The final image uses Alpine rather than the Go compiler image.

> Note: This example assumes the application is a valid Go project with a `main` package and the required Go module files.

---

## 3. Build and Run a Multi-Stage Image

Build the image:

```bash
docker build -t go-multistage-app .
```

Check the image size:

```bash
docker images go-multistage-app
```

Run the container:

```bash
docker run --rm go-multistage-app
```

The application runs from the final runtime image.

---

## 4. Build a Go Application Using Multi-Stage Builds

Let's create a simple Go application.

Project structure:

```text
go-app/
├── Dockerfile
├── go.mod
└── main.go
```

### Step 1: Create the project

```bash
mkdir go-app
cd go-app
```

### Step 2: Create `main.go`

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello from a Docker multi-stage build!")
}
```

### Step 3: Create `go.mod`

```go
module example.com/go-app

go 1.23
```

### Step 4: Create the Dockerfile

```dockerfile
# Stage 1: Build the application
FROM golang:1.23 AS builder

WORKDIR /app

COPY go.mod ./
COPY main.go ./

RUN CGO_ENABLED=0 GOOS=linux go build -o app .

# Stage 2: Runtime image
FROM alpine:3.20

WORKDIR /app

COPY --from=builder /app/app .

CMD ["./app"]
```

### Step 5: Build the image

```bash
docker build -t go-app .
```

### Step 6: Run the container

```bash
docker run --rm go-app
```

Output:

```text
Hello from a Docker multi-stage build!
```

The Go compiler is present in the builder stage but is not copied into the final image.

---

## 5. Use Named Build Stages

You can give each build stage a name using `AS`.

Example:

```dockerfile
FROM node:22 AS builder

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

FROM nginx:alpine AS production

COPY --from=builder /app/dist /usr/share/nginx/html
```

Here:

- `builder` is the build stage
- `production` is the final runtime stage
- `COPY --from=builder` copies files from the builder stage

Named stages make Dockerfiles easier to understand and maintain.

---

## 6. Copy Files from a Specific Stage

The `COPY --from` instruction copies files from another build stage.

Syntax:

```dockerfile
COPY --from=<stage_name> <source_path> <destination_path>
```

Example:

```dockerfile
COPY --from=builder /app/dist /usr/share/nginx/html
```

This copies the build output from the builder stage into the Nginx document root.

You can also copy from an external image:

```dockerfile
COPY --from=nginx:alpine /etc/nginx/nginx.conf /tmp/nginx.conf
```

This copies a file from an image without needing to create a separate container.

---

## 7. Build a Specific Stage

You can build a particular stage using the `--target` option.

Example Dockerfile:

```dockerfile
FROM golang:1.23 AS builder

WORKDIR /app

COPY . .

RUN go build -o app .

FROM alpine:3.20 AS runtime

WORKDIR /app

COPY --from=builder /app/app .

CMD ["./app"]
```

Build only the builder stage:

```bash
docker build --target builder -t go-app-builder .
```

Build the final runtime stage:

```bash
docker build --target runtime -t go-app-runtime .
```

This is useful when you want separate development, testing, and production stages.

---

## 8. Multi-Stage Builds for Node.js

Node.js applications often require development dependencies and build tools.

A multi-stage Dockerfile can separate the build environment from the production runtime.

Example:

```dockerfile
# Stage 1: Build
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# Stage 2: Production
FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

CMD ["node", "dist/index.js"]
```

This example assumes:

- The application has a `package-lock.json`
- `npm run build` creates a `dist` directory
- The application starts from `dist/index.js`
- Production dependencies are sufficient to run the application

The final image does not contain the full source tree or development dependencies copied from the builder stage.

For frameworks such as Next.js, the required runtime files and build output differ. Follow the framework's deployment requirements when creating the runtime stage.

---

## 9. Multi-Stage Builds for React Applications

A React application can be built in a Node.js stage and served using Nginx.

Example Dockerfile:

```dockerfile
# Stage 1: Build React application
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# Stage 2: Serve static files
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Build the image:

```bash
docker build -t react-multistage .
```

Run the container:

```bash
docker run -d \
  --name react-app \
  -p 8080:80 \
  react-multistage
```

Open:

```text
http://localhost:8080
```

For Create React App projects, the output directory is commonly `build` rather than `dist`. Adjust the `COPY` instruction according to your build tool.

---

## 10. Multi-Stage Builds and Image Size

Multi-stage builds can significantly reduce the final image size.

Example comparison:

```text
Single-stage image:
  Build tools
  Source code
  Development dependencies
  Runtime dependencies
  Application

Multi-stage image:
  Runtime dependencies
  Application
```

Check image sizes:

```bash
docker images
```

Inspect image layers:

```bash
docker history <image_name>
```

The actual size reduction depends on the application, base images, and files copied into the final stage.

---

## 11. Multi-Stage Builds and Security

Multi-stage builds improve security by excluding unnecessary files from the final image.

For example, the final image can avoid containing:

- Compilers
- Build tools
- Development dependencies
- Source code
- Temporary build artifacts

However, multi-stage builds do not automatically make an image secure.

You should still:

- Use trusted base images
- Scan images for vulnerabilities
- Run as a non-root user where possible
- Avoid storing secrets in build arguments or image layers
- Keep runtime dependencies updated

---

## 12. Use `.dockerignore` with Multi-Stage Builds

A `.dockerignore` file prevents unnecessary files from being sent to the Docker build context.

Example:

```dockerignore
node_modules
.git
.env
.env.*
!.env.example
dist
build
coverage
```

For a Go application:

```dockerignore
.git
.env
.env.*
*.log
```

This helps:

- Reduce build context size
- Improve build performance
- Avoid copying unnecessary files
- Reduce the risk of accidentally including sensitive files

Remember that `.dockerignore` excludes files from the build context. It does not remove files that are already copied into an image through another source.

---

## 13. Practical Example: Multi-Stage Build Workflow

For a compiled application, the workflow is:

```text
Source Code
    |
    v
Docker Build
    |
    v
Builder Stage
    |
    | Install build dependencies
    | Compile application
    v
Build Artifact
    |
    v
Runtime Stage
    |
    | Copy artifact
    | Configure runtime
    v
Final Image
    |
    v
Docker Container
```

Useful commands:

Build:

```bash
docker build -t myapp:1.0 .
```

List images:

```bash
docker images
```

Run:

```bash
docker run --rm myapp:1.0
```

Inspect layers:

```bash
docker history myapp:1.0
```

---

## 14. Common Errors

### Build artifact does not exist

Error example:

```text
COPY failed: file not found in build context
```

Check:

- Whether the build command completed successfully
- Whether the output directory or binary exists
- Whether the source path in `COPY --from` is correct
- Whether the stage name is correct

### Wrong stage name

Incorrect:

```dockerfile
COPY --from=build /app/app .
```

If the stage is named `builder`, use:

```dockerfile
COPY --from=builder /app/app .
```

### Runtime dependencies are missing

A compiled binary may still require shared libraries or runtime files.

Check:

- Required shared libraries
- Runtime configuration files
- Certificates
- Application assets
- Database or network configuration

For Go applications using CGO, a runtime image may need additional libraries. Disabling CGO can help produce a static binary for suitable applications, but it is not appropriate for every Go project.

### Application works in builder but fails in runtime

The builder image may contain dependencies that the runtime image does not.

Ensure that the final stage includes all required runtime dependencies and files.

---

## 15. Interview Questions

1. What is a Docker multi-stage build?
2. Why are multi-stage builds useful?
3. What does the `AS` keyword do in a Dockerfile?
4. What is the purpose of `COPY --from`?
5. Can you copy files from an external image using `COPY --from`?
6. What is the purpose of the `--target` option?
7. How do multi-stage builds reduce image size?
8. How can multi-stage builds improve container security?
9. What is the difference between a builder stage and a runtime stage?
10. Can you use multiple build stages in one Dockerfile?
11. How would you create a production image for a React application?
12. What are some common errors in multi-stage Docker builds?

---

## Summary

- Multi-stage builds use multiple `FROM` instructions.
- Each `FROM` starts a new build stage.
- Use `AS` to name stages.
- Use `COPY --from` to copy files between stages.
- Use `--target` to build a specific stage.
- Keep build tools and development dependencies out of the final runtime image.
- Use `.dockerignore` to reduce the build context.
- Multi-stage builds can reduce image size and attack surface.
- Verify that the final stage contains all required runtime dependencies.

---

## Next Module

[16. Docker Troubleshooting](../16-docker-troubleshooting/README.md)
