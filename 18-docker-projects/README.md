
# 18 — Docker Projects

This module contains three practical Docker projects:

1. Nginx Container
2. Node.js Container
3. MySQL Container

These projects help you practice Dockerfiles, image building, port mapping, environment variables, Docker Compose, and persistent storage.

## Prerequisites

Before starting, make sure Docker is installed and running.

Verify Docker:

```bash
docker --version
docker compose version
```

Check Docker status:

```bash
docker ps
```

---

# Project 1: Nginx Container

## Objective

Build a custom Docker image using Nginx and serve your own HTML page.

## Project Structure

```text
nginx-container/
├── Dockerfile
└── index.html
```

## Step 1: Create the files

```bash
cd 18-docker-projects/nginx-container

touch Dockerfile
touch index.html
```

## Step 2: Create the HTML page

Add the following content to `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Docker Nginx Project</title>
</head>
<body>
    <h1>Hello from Docker!</h1>
    <p>This website is running inside an Nginx container.</p>
</body>
</html>
```

## Step 3: Create the Dockerfile

Add the following content to `Dockerfile`:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

### Dockerfile Explanation

| Instruction | Purpose |
|---|---|
| `FROM nginx:alpine` | Uses the lightweight Nginx image |
| `COPY` | Copies the HTML file into the Nginx web directory |
| `EXPOSE 80` | Documents the port used by Nginx |

## Step 4: Build the Docker image

```bash
docker build -t my-nginx-project .
```

Verify the image:

```bash
docker images
```

## Step 5: Run the container

```bash
docker run -d \
  --name nginx-project \
  -p 8080:80 \
  my-nginx-project
```

Port mapping:

```text
Host Port:      8080
Container Port: 80
```

## Step 6: Test the application

Open your browser:

```text
http://localhost:8080
```

Or use curl:

```bash
curl http://localhost:8080
```

You should see your custom HTML page.

## Step 7: Check container logs

```bash
docker logs nginx-project
```

Follow logs:

```bash
docker logs -f nginx-project
```

## Step 8: Cleanup

```bash
docker stop nginx-project
docker rm nginx-project
```

Remove the image:

```bash
docker rmi my-nginx-project
```

---

# Project 2: Node.js Container

## Objective

Create a simple Node.js application and run it inside a Docker container.

## Project Structure

```text
nodejs-container/
├── Dockerfile
├── package.json
├── server.js
└── .dockerignore
```

## Step 1: Create the files

```bash
cd 18-docker-projects/nodejs-container

touch Dockerfile
touch package.json
touch server.js
touch .dockerignore
```

## Step 2: Create package.json

```json
{
  "name": "docker-nodejs-project",
  "version": "1.0.0",
  "description": "A simple Node.js application running in Docker",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  }
}
```

## Step 3: Create server.js

```javascript
const http = require("http");

const PORT = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
    res.writeHead(200, {
        "Content-Type": "text/html"
    });

    res.end(`
        <h1>Hello from Node.js!</h1>
        <p>This application is running inside a Docker container.</p>
    `);
});

server.listen(PORT, "0.0.0.0", () => {
    console.log(`Server is running on port ${PORT}`);
});
```

### Important

The application listens on `0.0.0.0` so it can accept connections from outside the container.

If it listens only on `localhost` inside the container, port mapping may not allow access from the host.

## Step 4: Create the Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json ./

RUN npm install --omit=dev

COPY --chown=node:node server.js ./

USER node

EXPOSE 3000

CMD ["npm", "start"]
```

### Dockerfile Explanation

| Instruction | Purpose |
|---|---|
| `FROM node:22-alpine` | Uses a lightweight Node.js image |
| `WORKDIR /app` | Sets the working directory |
| `COPY package.json` | Copies application metadata |
| `RUN npm install` | Installs application dependencies |
| `COPY --chown` | Copies the application file with correct ownership |
| `USER node` | Runs the application as a non-root user |
| `EXPOSE 3000` | Documents the application port |
| `CMD` | Starts the Node.js application |

## Step 5: Create .dockerignore

```text
node_modules
npm-debug.log
.git
.env
```

The `.dockerignore` file prevents unnecessary files from being copied into the Docker build context.

## Step 6: Build the image

```bash
docker build -t my-nodejs-project .
```

Verify:

```bash
docker images
```

## Step 7: Run the container

```bash
docker run -d \
  --name nodejs-project \
  -p 3000:3000 \
  my-nodejs-project
```

## Step 8: Test the application

Open:

```text
http://localhost:3000
```

Or:

```bash
curl http://localhost:3000
```

## Step 9: Check logs

```bash
docker logs nodejs-project
```

Follow logs:

```bash
docker logs -f nodejs-project
```

## Step 10: Cleanup

```bash
docker stop nodejs-project
docker rm nodejs-project
```

Remove the image:

```bash
docker rmi my-nodejs-project
```

---

# Project 3: MySQL Container

## Objective

Run a MySQL database using Docker Compose and store database files in a persistent Docker volume.

## Project Structure

```text
mysql-container/
├── compose.yaml
├── .env.example
└── .gitignore
```

## Step 1: Create the files

```bash
cd 18-docker-projects/mysql-container

touch compose.yaml
touch .env.example
touch .gitignore
```

## Step 2: Create .env.example

```env
MYSQL_ROOT_PASSWORD=change_this_root_password
MYSQL_DATABASE=appdb
MYSQL_USER=appuser
MYSQL_PASSWORD=change_this_app_password
```

This file is an example configuration.

Create your actual `.env` file from it:

```bash
cp .env.example .env
```

Edit `.env` and use your own strong passwords.

Do not commit your actual `.env` file to Git.

## Step 3: Create .gitignore

```text
.env
```

This prevents your local environment file from being committed.

## Step 4: Create compose.yaml

```yaml
services:
  db:
    image: mysql:8.4
    container_name: mysql-project
    restart: unless-stopped

    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}

    ports:
      - "127.0.0.1:3306:3306"

    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

### Compose File Explanation

| Configuration | Purpose |
|---|---|
| `image` | Uses the official MySQL image |
| `container_name` | Assigns a container name |
| `restart` | Restarts the container unless explicitly stopped |
| `environment` | Configures MySQL credentials and database |
| `ports` | Publishes MySQL on the host's localhost |
| `volumes` | Stores database files persistently |

The port is bound to `127.0.0.1`, so MySQL is not directly exposed on every network interface of the host.

## Step 5: Start MySQL

```bash
docker compose up -d
```

Check containers:

```bash
docker compose ps
```

## Step 6: Check MySQL logs

```bash
docker compose logs db
```

Follow logs:

```bash
docker compose logs -f db
```

Wait until MySQL has completed initialization before connecting.

## Step 7: Connect to MySQL

Connect using the application user:

```bash
docker exec -it mysql-project \
  mysql -uappuser -p appdb
```

Enter the password configured in `.env`.

You can also connect as root:

```bash
docker exec -it mysql-project \
  mysql -uroot -p
```

## Step 8: Run SQL commands

Inside the MySQL prompt:

```sql
SHOW DATABASES;

USE appdb;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO users (name)
VALUES ('Swapnil');

SELECT * FROM users;
```

Exit MySQL:

```sql
EXIT;
```

## Step 9: Verify persistent storage

Check volumes:

```bash
docker volume ls
```

Inspect the volume:

```bash
docker volume inspect mysql-container_mysql_data
```

The volume stores database files outside the container's writable layer.

If the container is removed and recreated, the data remains in the volume.

## Step 10: Stop the project

```bash
docker compose down
```

This removes the container and network but preserves the named volume.

Start it again:

```bash
docker compose up -d
```

Verify that your database and table still exist.

## Step 11: Remove the project completely

```bash
docker compose down -v
```

**Warning:** This removes the named volume and permanently deletes the database data stored in it.

## Important MySQL Notes

- Keep database passwords out of Git.
- Use Docker volumes for persistent database storage.
- Do not expose MySQL publicly unless required and properly secured.
- Changing environment passwords after the database has already initialized does not automatically change existing MySQL user passwords.
- For production, use proper secrets management, backups, and access controls.

---

# Troubleshooting

## 1. Port is already in use

Example error:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Check which process or container is using the port:

```bash
docker ps
```

Use a different host port:

```bash
docker run -d -p 8081:80 my-nginx-project
```

## 2. Container exits immediately

Check:

```bash
docker ps -a
docker logs container_name
```

The logs usually show the reason for the failure.

## 3. Cannot connect to Node.js application

Check that:

- The application listens on `0.0.0.0`.
- The container is running.
- The port mapping is correct.

```bash
docker ps
```

## 4. MySQL is not ready

Check the logs:

```bash
docker compose logs -f db
```

MySQL may take some time to initialize on the first startup.

## 5. MySQL data disappeared

Check whether the volume was removed:

```bash
docker volume ls
```

Remember that:

```bash
docker compose down
```

preserves named volumes, while:

```bash
docker compose down -v
```

removes them.

---

# Interview Questions

## Q1. What is the purpose of a Dockerfile?

A Dockerfile contains instructions used to build a Docker image.

## Q2. What is the difference between `COPY` and `ADD`?

`COPY` copies files and directories from the build context into the image.

`ADD` supports additional features such as extracting local tar archives and handling remote URLs. Prefer `COPY` when those extra features are not needed.

## Q3. Why do we use port mapping?

Port mapping allows applications running inside a container to be accessed through a port on the host.

Example:

```bash
docker run -p 8080:80 nginx
```

Host port `8080` maps to container port `80`.

## Q4. Why should applications run as a non-root user?

Running applications as a non-root user reduces the impact of a security compromise.

## Q5. What is the purpose of Docker volumes?

Volumes provide persistent storage that exists independently of a container's lifecycle.

## Q6. What is Docker Compose?

Docker Compose is used to define and manage applications consisting of one or more containers using a YAML configuration file.

## Q7. What happens when a container is deleted?

The container's writable layer is deleted. Data stored in a separately managed volume can remain.

## Q8. Why use `.dockerignore`?

It prevents unnecessary files from entering the Docker build context, reducing build time and avoiding accidental inclusion of files such as `.env` or `node_modules`.

---

# Summary

In this module, you built three Docker projects:

- Nginx container serving a custom HTML page.
- Node.js application running inside a Docker container.
- MySQL database running with Docker Compose and persistent storage.

You practiced:

- Writing Dockerfiles.
- Building custom images.
- Running containers.
- Publishing ports.
- Reading container logs.
- Using environment variables.
- Managing persistent volumes.
- Running multi-container applications with Docker Compose.

**Next Module:** [19 — Docker Cheatsheet](../19-docker-cheatsheet/README.md)
