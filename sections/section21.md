# Section 21: Git-Based Deployment
## Deploying Your Application from Git to Production

> **"Deployment isn't copying files. It's executing a repeatable process that transforms source code into a running production application."**

---

# Production Story

It's Wednesday.

Your API has a bug.

You fix it locally.

```bash
git add .

git commit -m "Fix login validation"

git push origin main
```

Five minutes later.

Your Team Lead asks:

> "Is the fix live?"

You reply:

> "No."

He asks:

> "Why?"

You answer:

> "I pushed the code."

He smiles.

> "GitHub isn't your production server."

That's one of the biggest lessons every backend engineer learns.

Pushing code to GitHub does **not** deploy your application.

Deployment is a separate process.

---

# Introduction

Let's understand the difference.

```mermaid
flowchart LR

Developer

--> GitHub

--> Production Server
```

Many beginners think:

```
git push

↓

Website Updated
```

That is **not** how most traditional deployments work.

Instead,

the server must receive the latest code.

Build it.

Restart the application.

Only then do users see the changes.

---

# Our Current Architecture

```mermaid
flowchart LR

Developer

--> GitHub

Production Server

--> PM2

--> Node.js

Users

--> Nginx

--> PM2
```

Notice something.

GitHub and the Production Server are separate systems.

---

# Deployment Pipeline

A typical deployment looks like this.

```mermaid
flowchart LR

Code

--> Commit

--> Push

--> Server

--> Pull

--> Install

--> Build

--> Restart

--> Users
```

Every deployment follows these steps.

---

# Step 1: Push Code

Local machine.

```bash
git add .

git commit -m "Add payment API"

git push origin main
```

The repository now contains the latest code.

Production is still running the previous version.

---

# Step 2: SSH into the Server

```bash
ssh production
```

Now you're inside the production machine.

---

# Step 3: Navigate to the Project

Example.

```bash
cd /var/www/backend
```

Most production applications live inside:

```
/var/www
```

or

```
/home/ubuntu/apps
```

depending on the team's conventions.

---

# Step 4: Check Git Status

Before pulling,

verify the repository.

```bash
git status
```

Expected output.

```
On branch main

nothing to commit
```

This ensures the working tree is clean.

---

# Step 5: Pull Latest Code

```bash
git pull origin main
```

Now the production server has the latest source code.

Notice:

Only the files changed.

The application has **not** restarted yet.

---

# Step 6: Install Dependencies

If `package.json` changed,

run:

```bash
npm install
```

This installs any new dependencies.

If no dependencies changed,

this step may complete quickly.

---

# Step 7: Build the Application

For TypeScript.

```bash
npm run build
```

Example.

```
src/

↓

dist/
```

The build generates production-ready JavaScript.

For plain JavaScript projects,

this step may not exist.

---

# Step 8: Restart PM2

```bash
pm2 restart backend
```

PM2 starts the latest build.

Users now receive the updated application.

---

# Complete Manual Deployment

```mermaid
sequenceDiagram

participant Developer

participant GitHub

participant Server

participant PM2

Developer->>GitHub: git push

Developer->>Server: SSH

Server->>GitHub: git pull

Server->>Server: npm install

Server->>Server: npm run build

Server->>PM2: restart

PM2-->>Users: Updated Application
```

---

# Why Restart Is Necessary

Suppose PM2 is running:

```
Version 1
```

You pull:

```
Version 2
```

PM2 continues executing:

```
Version 1
```

because the process is already in memory.

Restarting loads the updated code.

---

# Typical Production Directory

```text
/var/www/backend

├── src

├── dist

├── package.json

├── ecosystem.config.js

├── .env

└── node_modules
```

Notice:

`.env` stays on the server.

It is **not** pulled from Git.

---

# Production Branch Strategy

Many teams deploy only from:

```
main
```

or

```
release
```

Never deploy feature branches directly to production.

Example.

```text
feature/login

↓

develop

↓

main

↓

Production
```

---

# Deployment Script

Instead of typing commands repeatedly,

create:

```bash
deploy.sh
```

Example.

```bash
#!/bin/bash

git pull origin main

npm install

npm run build

pm2 restart backend
```

Run:

```bash
bash deploy.sh
```

This reduces human error.

---

# Zero Manual Typing

Eventually,

deployment becomes:

```bash
./deploy.sh
```

One command.

Entire deployment.

---

# Handling Build Failures

Suppose.

```bash
npm run build
```

fails.

Should you restart PM2?

Absolutely not.

The old version is still running.

Fix the issue first.

Only restart after a successful build.

---

# Deployment Order Matters

Correct order.

```mermaid
flowchart TD

Pull

↓

Install

↓

Build

↓

Restart
```

Incorrect order.

```
Restart

↓

Build
```

Users would receive errors.

---

# Rollback Strategy

Suppose today's deployment breaks production.

Options.

- Revert the Git commit.
- Deploy the previous release.
- Restore the previous build.

Example.

```bash
git log
```

Identify the previous commit.

```bash
git checkout <commit>
```

Build again.

Restart PM2.

Production returns to the earlier version.

---

# Maintenance Mode

Some applications temporarily display:

```
We'll be back shortly.
```

during deployment.

Large systems often avoid this using advanced deployment strategies.

We'll study those later.

---

# Production Checklist

Before deploying,

verify:

- Tests passing
- Build successful
- Environment variables correct
- Database migrations ready
- PM2 healthy
- Disk space available
- Backup completed

Never deploy blindly.

---

# Common Production Mistakes

## Pulling Without Checking Branch

Always verify.

```bash
git branch
```

Deploying the wrong branch is surprisingly common.

---

## Forgetting npm install

New dependency added.

Production crashes because it isn't installed.

---

## Forgetting Build

TypeScript changes exist.

Old compiled files remain.

Users never receive the update.

---

## Forgetting Restart

Code updated.

PM2 still serves the previous version.

---

## Editing Files Directly on the Server

Never modify application code manually in production.

Production should always reflect Git.

---

# Senior Deployment Workflow

Experienced engineers typically follow:

1.

```bash
git status
```

---

2.

```bash
git pull
```

---

3.

```bash
npm install
```

---

4.

```bash
npm run build
```

---

5.

Verify build success.

---

6.

```bash
pm2 restart backend
```

---

7.

Verify:

```bash
pm2 logs
```

---

8.

Test API endpoints.

---

Only after verification is the deployment considered complete.

---

# Common Misconceptions

## "GitHub Hosts My Backend"

No.

GitHub stores source code.

Your application runs on your production server.

---

## "git pull Restarts My Application"

No.

Git updates files.

PM2 continues running the previous process until restarted.

---

## "Restarting PM2 Rebuilds My Application"

No.

PM2 only starts existing files.

Build first.

Restart second.

---

# Interview Questions

1. Why doesn't `git push` deploy an application?
2. What is the purpose of `git pull` on the server?
3. Why is `npm install` sometimes necessary?
4. Why is `npm run build` required for TypeScript projects?
5. Why must PM2 be restarted after deployment?
6. What is a deployment script?
7. What is a rollback?
8. Why shouldn't production files be edited manually?
9. What should be checked before deployment?
10. What is the correct deployment order?

---

# Hands-on Lab

Deploy a simple Express or NestJS application.

Practice the complete workflow.

1. Push code.

```bash
git push origin main
```

2. SSH into the server.

3. Pull the latest code.

```bash
git pull origin main
```

4. Install dependencies.

```bash
npm install
```

5. Build.

```bash
npm run build
```

6. Restart PM2.

```bash
pm2 restart backend
```

7. Verify logs.

```bash
pm2 logs backend
```

8. Test the application.

Repeat until the deployment process becomes second nature.

---

# Summary

In this section, we learned:

- `git push` updates the repository, not the production server.
- Production deployments involve pulling code, installing dependencies, building the application, and restarting the running process.
- Deployment should always follow a repeatable, documented sequence.
- Build failures should stop the deployment before restart.
- Rollback strategies are essential for production stability.
- Deployment scripts reduce manual work and prevent mistakes.

Our production architecture now looks like this:

```mermaid
flowchart LR

Developer

--> GitHub

GitHub

--> Production Server

Production Server

--> Git Pull

--> npm install

--> npm run build

--> PM2

--> Nginx

--> Users
```

At this point, you can confidently deploy application code.

However, one critical component is still missing.

Our application depends on a database.

Where should PostgreSQL run?

Should it be installed on the same server?

A separate server?

A managed database service like Amazon RDS?

How do we back it up?

How do we run migrations safely without losing production data?

In the next section, we'll explore **PostgreSQL in Production**, covering installation, security, backups, migrations, connection pooling, and the architecture used by professional engineering teams.