# Section 24: Docker Compose
## Running an Entire Application Stack with One Command

> **"Real applications rarely consist of a single container. Docker Compose lets you define your entire infrastructure as code."**

---

# Production Story

You have successfully Dockerized your Node.js API.

Running it is easy.

```bash
docker run node-api
```

A few days later, your project grows.

Now your application needs:

- Node.js API
- PostgreSQL
- Redis
- Nginx

You start PostgreSQL.

```bash
docker run postgres
```

Then Redis.

```bash
docker run redis
```

Then Node.js.

```bash
docker run node-api
```

Finally Nginx.

```bash
docker run nginx
```

Four terminals.

Four commands.

Four different configurations.

Your Team Lead asks,

> "Can you start the whole project with one command?"

You can't.

Then he introduces you to Docker Compose.

---

# Introduction

Without Docker Compose:

```mermaid
flowchart LR

docker_run_Node

docker_run_Postgres

docker_run_Redis

docker_run_Nginx
```

Every container is managed separately.

This becomes difficult very quickly.

Docker Compose solves this.

---

# What is Docker Compose?

Docker Compose is a tool that allows you to define multiple containers inside one configuration file.

Instead of:

```bash
docker run ...

docker run ...

docker run ...

docker run ...
```

You write one file.

```
docker-compose.yml
```

Then execute one command.

```bash
docker compose up
```

Everything starts automatically.

---

# Real World Analogy

Imagine starting an office.

Without Docker Compose,

you must individually switch on:

- Lights
- Air Conditioning
- Computers
- Internet
- Security System

Docker Compose is like pressing:

```
Start Office
```

Everything starts together.

---

# Compose Architecture

```mermaid
flowchart LR

Docker Compose

--> Node.js

Docker Compose

--> PostgreSQL

Docker Compose

--> Redis

Docker Compose

--> Nginx
```

One configuration.

Entire application stack.

---

# docker-compose.yml

The heart of Docker Compose.

Example.

```yaml
services:
```

Everything is defined inside this file.

Infrastructure becomes version controlled.

---

# Basic Example

```yaml
version: "3.9"

services:

  backend:

    image: node:22

  postgres:

    image: postgres:16
```

Two containers.

One command.

---

# Understanding Services

Each service represents one container.

Example.

```yaml
services:

  backend:

  postgres:

  redis:

  nginx:
```

Compose creates one container for each service.

---

# Building Instead of Pulling

Most applications don't use prebuilt images.

Instead they build locally.

```yaml
services:

  backend:

    build: .
```

Docker reads:

```
Dockerfile
```

and builds the image automatically.

---

# Container Names

```yaml
container_name: backend
```

Instead of random IDs,

containers receive meaningful names.

---

# Port Mapping

Suppose Node.js runs inside the container on:

```
3000
```

Expose it.

```yaml
ports:

  - "3000:3000"
```

Meaning.

```
Host

↓

3000

↓

Container

↓

3000
```

---

# Environment Variables

Instead of hardcoding.

```yaml
environment:

  DATABASE_URL=...

  JWT_SECRET=...
```

Containers receive environment variables during startup.

---

# Using .env

Even better.

```yaml
env_file:

  - .env
```

Keeps secrets outside the Compose file.

---

# Volumes

Containers are temporary.

Data inside them disappears when removed.

Volumes provide persistent storage.

```yaml
volumes:

  postgres_data:
```

Attach it.

```yaml
volumes:

  - postgres_data:/var/lib/postgresql/data
```

Now PostgreSQL data survives container recreation.

---

# Networks

Compose automatically creates a private network.

```mermaid
flowchart LR

Backend

--> PostgreSQL

Backend

--> Redis

Nginx

--> Backend
```

Containers communicate using service names.

No IP addresses required.

---

# Connecting Services

Instead of.

```
localhost
```

Use the service name.

Example.

```env
DATABASE_URL=

postgres://user:pass@postgres:5432/app
```

Notice.

```
postgres
```

is the service name.

Docker resolves it automatically.

---

# depends_on

Some services depend on others.

Example.

```yaml
depends_on:

  - postgres
```

Docker starts PostgreSQL before Node.js.

Important.

This controls startup order,

not application readiness.

Your application should still handle retrying connections if PostgreSQL is still initializing.

---

# Restart Policies

Example.

```yaml
restart: always
```

If the container exits,

Docker automatically restarts it.

Very useful for production.

---

# Complete Example

```yaml
version: "3.9"

services:

  backend:

    build: .

    ports:

      - "3000:3000"

    env_file:

      - .env

    depends_on:

      - postgres

  postgres:

    image: postgres:16

    restart: always

    volumes:

      - postgres_data:/var/lib/postgresql/data

volumes:

  postgres_data:
```

This is a typical small production setup.

---

# Starting Everything

```bash
docker compose up
```

Docker will:

- Build images
- Create network
- Create volumes
- Start containers

All automatically.

---

# Background Mode

```bash
docker compose up -d
```

Runs the stack in detached mode.

Preferred for long-running environments.

---

# Stopping Everything

```bash
docker compose down
```

Containers stop.

Network is removed.

Volumes remain unless explicitly removed.

---

# Viewing Running Services

```bash
docker compose ps
```

Displays every service.

---

# Viewing Logs

Entire project.

```bash
docker compose logs
```

One service.

```bash
docker compose logs backend
```

Follow logs.

```bash
docker compose logs -f backend
```

---

# Rebuilding

Suppose code changes.

```bash
docker compose up --build
```

Docker rebuilds the image before starting containers.

---

# Scaling

Example.

```bash
docker compose up --scale backend=3
```

Three backend containers.

Useful for testing.

Production scaling is often handled by orchestration platforms rather than Compose.

---

# Complete Startup Flow

```mermaid
sequenceDiagram

participant Developer

participant Compose

participant Docker

participant Backend

participant Database

Developer->>Compose: docker compose up

Compose->>Docker: Build Images

Compose->>Docker: Create Network

Compose->>Database: Start

Compose->>Backend: Start

Backend->>Database: Connect
```

---

# Directory Structure

Example.

```text
project/

├── Dockerfile

├── docker-compose.yml

├── .env

├── package.json

├── src/

└── prisma/
```

Everything required to run the project lives together.

---

# Common Production Mistakes

## Using localhost

Inside containers,

```
localhost
```

refers to the current container,

not another service.

Use the Compose service name instead.

---

## Forgetting Volumes

Without volumes,

database data disappears when containers are removed.

---

## Hardcoding Secrets

Never commit passwords into `docker-compose.yml`.

Use environment variables or secret management.

---

## Assuming depends_on Waits for Readiness

It only starts containers in order.

It does not guarantee PostgreSQL is ready to accept connections.

---

# Senior Docker Compose Checklist

Before production.

- Named volumes configured
- Environment variables externalized
- Restart policies defined
- Networks verified
- Images versioned
- Health checks considered
- Secrets protected

---

# Common Misconceptions

## "Docker Compose Is Docker"

No.

Docker runs containers.

Docker Compose manages groups of containers.

---

## "Compose Is Only for Development"

Not entirely.

Many small and medium production deployments use Docker Compose successfully.

Large distributed systems often move to Kubernetes.

---

## "Containers Need Static IP Addresses"

No.

Docker networking resolves services by name.

---

# Interview Questions

1. What is Docker Compose?
2. Why use Compose instead of multiple `docker run` commands?
3. What is a service?
4. What is the purpose of a volume?
5. Why shouldn't containers use `localhost` to reach each other?
6. What does `depends_on` do?
7. Difference between `docker compose up` and `docker compose down`?
8. Why use `.env` with Compose?
9. What is the purpose of Docker networks?
10. Why is persistent storage important for databases?

---

# Hands-on Lab

1. Create a simple Express application.

2. Create a `Dockerfile`.

3. Create a `docker-compose.yml`.

4. Add:

- Backend
- PostgreSQL

5. Configure:

```env
DATABASE_URL
```

6. Start the stack.

```bash
docker compose up -d
```

7. Verify:

```bash
docker compose ps
```

8. View logs.

```bash
docker compose logs -f
```

9. Stop everything.

```bash
docker compose down
```

10. Restart and verify that PostgreSQL data persists through the volume.

---

# Summary

In this section, we learned:

- Docker Compose manages multiple containers using a single configuration file.
- Services define the containers in an application stack.
- Networks allow containers to communicate using service names.
- Volumes provide persistent storage for stateful services like PostgreSQL.
- Environment variables and `.env` files simplify configuration.
- `docker compose up` starts the complete application stack with one command.
- Compose makes infrastructure reproducible and version-controlled.

Our architecture now looks like this:

```mermaid
flowchart LR

Docker_Compose

--> Nginx

Docker_Compose

--> Node.js

Docker_Compose

--> PostgreSQL

Docker_Compose

--> Redis
```

Everything can now be started with a single command.

But one manual step still remains.

Every deployment still requires someone to:

- Pull the latest code
- Build the application
- Run tests
- Build Docker images
- Restart services

Professional engineering teams automate this entire workflow.

Instead of deploying manually, they rely on **Continuous Integration and Continuous Deployment (CI/CD)** pipelines.

In the next section, we'll build a complete **CI/CD pipeline using GitHub Actions**, where a simple `git push` can automatically test, build, and deploy your application to production.