# Section 23: Docker Fundamentals
## Solving "It Works on My Machine"

> **"Docker doesn't just package your application. It packages the environment your application needs to run."**

---

# Production Story

Your team has finished building a new Node.js API.

Everything works perfectly on your laptop.

You push the code.

Another developer pulls it.

Runs:

```bash
npm install

npm run dev
```

Immediately.

```
Error

Node version mismatch
```

They fix the Node version.

Run again.

```
Database connection failed
```

They install PostgreSQL.

Run again.

```
OpenSSL library missing
```

They install it.

Run again.

```
Port already in use
```

Three hours later.

The application finally starts.

Your Team Lead says,

> "Let's Dockerize it."

Suddenly,

every developer,

every QA engineer,

every staging server,

and every production server

runs the **exact same environment**.

That is the real power of Docker.

---

# Introduction

Until now, deploying an application meant installing everything manually.

```mermaid
flowchart LR

Ubuntu

--> Node.js

--> npm

--> PM2

--> PostgreSQL

--> Nginx

--> Application
```

Every server needed the same setup.

If one dependency differed,

unexpected issues could appear.

Docker solves this problem.

---

# What is Docker?

Docker is a platform for packaging applications together with all the software they need.

Instead of sharing only:

```
Application Code
```

you package:

```
Application

+

Node.js

+

Libraries

+

Configuration

+

Runtime
```

Everything travels together.

---

# Real World Analogy

Imagine you're moving to another city.

Without Docker,

you carry furniture separately.

- Table
- Chair
- TV
- Bed

Something is always forgotten.

Docker is like packing everything into one shipping container.

```
Container

↓

Everything Inside

↓

Move Anywhere
```

No missing pieces.

---

# Traditional Deployment

```mermaid
flowchart LR

Developer

--> Code

Server

--> Install Node

--> Install npm

--> Install PM2

--> Install Dependencies

--> Run Application
```

Many manual steps.

---

# Docker Deployment

```mermaid
flowchart LR

Developer

--> Docker Image

--> Server

--> Docker Container

--> Running Application
```

Only Docker needs to be installed on the server.

---

# Important Terms

Before writing Docker files,

understand these concepts.

---

# Docker Engine

Docker Engine is the software installed on your machine.

It manages:

- Images
- Containers
- Networks
- Volumes

Think of it as the runtime environment.

---

# Docker Image

An **Image** is a blueprint.

It contains:

- Operating System
- Node.js
- Application Code
- Dependencies
- Configuration

Images are **read-only**.

Example.

```
Node.js API Image
```

---

# Docker Container

A **Container** is a running instance of an Image.

Think of it like this.

```
Image

↓

Run

↓

Container
```

One Image can create many Containers.

---

# Image vs Container

Image

```
Recipe
```

Container

```
Cooked Food
```

Recipe

↓

Multiple Meals

Similarly,

One Image

↓

Many Containers

---

# Docker Registry

Where Images are stored.

Examples

- Docker Hub
- GitHub Container Registry
- Amazon ECR
- Google Artifact Registry

Think of it as GitHub,

but for Docker Images.

---

# Docker Workflow

```mermaid
flowchart LR

Dockerfile

--> Build Image

--> Push Registry

--> Pull Image

--> Run Container
```

This is the lifecycle you'll use in production.

---

# Installing Docker (Ubuntu)

```bash
sudo apt update

sudo apt install docker.io
```

Verify installation.

```bash
docker --version
```

---

# Starting Docker

```bash
sudo systemctl start docker
```

Enable on boot.

```bash
sudo systemctl enable docker
```

---

# First Docker Command

Run.

```bash
docker run hello-world
```

If everything is installed correctly,

Docker downloads the image and runs it.

---

# Understanding Images

View downloaded Images.

```bash
docker images
```

Example.

```
REPOSITORY

TAG

IMAGE ID

SIZE
```

---

# Understanding Containers

View running Containers.

```bash
docker ps
```

View all Containers.

```bash
docker ps -a
```

---

# Pulling an Image

Example.

```bash
docker pull node:22
```

Docker downloads the official Node.js Image.

Nothing runs yet.

Only the Image is downloaded.

---

# Running a Container

```bash
docker run node:22
```

Docker performs three steps.

```mermaid
flowchart LR

Image Missing

--> Download

--> Create Container

--> Run
```

---

# Running Interactive Mode

```bash
docker run -it node:22 bash
```

Now you're inside the container.

Try.

```bash
node -v
```

You'll notice:

Node.js is already installed.

---

# Container Isolation

Imagine your laptop has:

```
Node 20
```

The container runs:

```
Node 22
```

Both coexist without conflict.

Containers isolate their environments.

---

# Stopping a Container

First, list running containers.

```bash
docker ps
```

Stop.

```bash
docker stop CONTAINER_ID
```

---

# Removing a Container

```bash
docker rm CONTAINER_ID
```

Remember.

Stopping a container does **not** remove it.

---

# Removing an Image

```bash
docker rmi IMAGE_ID
```

Only possible if no containers depend on it.

---

# Naming Containers

Instead of random IDs,

assign a name.

```bash
docker run --name backend node:22
```

Now you can reference:

```
backend
```

instead of a long container ID.

---

# Running in Detached Mode

Normally,

containers attach to your terminal.

Run in the background.

```bash
docker run -d node:22
```

This is the most common production mode.

---

# Viewing Logs

```bash
docker logs CONTAINER_ID
```

Follow live logs.

```bash
docker logs -f backend
```

Very similar to:

```bash
pm2 logs
```

---

# Executing Commands

Run commands inside a running container.

```bash
docker exec -it backend bash
```

Useful for debugging.

---

# Container Lifecycle

```mermaid
stateDiagram-v2

[*] --> Created

Created --> Running

Running --> Stopped

Stopped --> Removed
```

Every container follows this lifecycle.

---

# Why Containers Are Lightweight

Docker containers share the host operating system kernel.

Unlike virtual machines,

they do **not** bundle an entire operating system for each application.

This makes them:

- Faster to start
- Smaller
- More efficient

---

# Docker vs Virtual Machine

```mermaid
flowchart LR

subgraph VM

OS1

OS2

OS3

end

subgraph Docker

Container1

Container2

Container3

end
```

Virtual Machines include complete guest operating systems.

Docker Containers share the host kernel while isolating applications.

As a result,

containers generally consume fewer resources and start much faster.

---

# Common Docker Commands

Check version.

```bash
docker --version
```

List Images.

```bash
docker images
```

List running Containers.

```bash
docker ps
```

Run Container.

```bash
docker run
```

Stop Container.

```bash
docker stop
```

Remove Container.

```bash
docker rm
```

Remove Image.

```bash
docker rmi
```

View Logs.

```bash
docker logs
```

Execute Command.

```bash
docker exec
```

---

# Common Production Mistakes

## Treating Containers Like Virtual Machines

Containers are designed to be replaceable.

Avoid manually changing files inside running containers.

Rebuild the image instead.

---

## Forgetting Detached Mode

Production containers should usually run using:

```bash
-d
```

---

## Using Latest Tag

Avoid.

```bash
node:latest
```

Prefer versioned images.

```bash
node:22
```

This makes deployments reproducible.

---

## Storing Data Inside Containers

Containers are ephemeral.

If the container is removed,

its internal filesystem is removed too.

Persistent data should be stored in volumes or external databases.

---

# Senior Docker Checklist

Before production.

- Use official base images.
- Pin image versions.
- Keep images small.
- Never edit running containers manually.
- Store secrets outside the image.
- Verify logs.
- Keep containers stateless whenever possible.

---

# Common Misconceptions

## "Docker Is a Virtual Machine"

No.

Containers share the host operating system kernel.

---

## "Docker Replaces Linux"

No.

Docker runs on top of Linux (or a Linux-compatible layer).

---

## "Docker Automatically Scales Applications"

No.

Docker packages applications.

Scaling requires orchestration tools such as Kubernetes or Docker Swarm.

---

# Interview Questions

1. What is Docker?
2. Difference between an Image and a Container?
3. Why is Docker useful?
4. What problem does Docker solve?
5. Difference between Docker and a Virtual Machine?
6. What is Docker Hub?
7. What is detached mode?
8. Why shouldn't you use the `latest` image tag in production?
9. Why are containers considered ephemeral?
10. What command lets you execute a shell inside a running container?

---

# Hands-on Lab

1. Install Docker.

2. Verify installation.

```bash
docker --version
```

3. Run the official hello-world image.

```bash
docker run hello-world
```

4. Pull the Node.js image.

```bash
docker pull node:22
```

5. Start a Node.js container.

```bash
docker run -it node:22 bash
```

6. Verify Node.js.

```bash
node -v
```

7. Exit the container.

8. List containers.

```bash
docker ps -a
```

9. Remove the container.

10. Explore Docker Hub and identify official images for Node.js, PostgreSQL, and Nginx.

---

# Summary

In this section, we learned:

- Docker packages applications together with their runtime environment.
- Images are templates, while Containers are running instances of those images.
- Docker eliminates many environment-specific issues.
- Containers are isolated and lightweight.
- Images are portable and can run consistently across development, staging, and production.
- Docker provides a standardized deployment workflow.

Our architecture is beginning to evolve:

```mermaid
flowchart LR

Docker_Image

-->

Docker_Container

-->

Node.js

-->

PostgreSQL
```

But one major question remains.

We can start **one** container.

What if our application requires **multiple services**?

For example:

- Node.js API
- PostgreSQL
- Redis
- Nginx

Do we start each container manually?

How do they communicate?

How do we start the entire application stack with a single command?

In the next section, we'll learn **Docker Compose**, the tool that lets us define and run an entire multi-container application using a single configuration file.