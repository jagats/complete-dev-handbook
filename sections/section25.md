# Section 25: CI/CD with GitHub Actions
## Automating Build, Test, and Deployment

> **"A deployment should be a repeatable process, not a manual checklist."**

---

# Production Story

It's Friday evening.

You have a critical bug fix.

Normally your deployment looks like this.

```text
SSH into Server

↓

git pull

↓

npm install

↓

npm run build

↓

pm2 restart

↓

Verify Logs

↓

Test Website
```

Nothing unusual.

Except today.

You accidentally skip one command.

```
npm run build
```

PM2 restarts.

The API immediately crashes.

Production goes down.

Customers cannot log in.

The bug wasn't in your code.

The bug was in your deployment process.

Your Team Lead says,

> "If deployment depends on humans remembering every step, production will eventually fail."

The solution is:

**CI/CD**

---

# Introduction

Until now our deployment looks like this.

```mermaid
flowchart LR

Developer

-->

GitHub

-->

SSH Server

-->

Manual Deployment

-->

Production
```

Every deployment requires manual work.

Professional teams automate this.

---

# What is CI/CD?

CI/CD consists of two parts.

```
CI

↓

Continuous Integration
```

```
CD

↓

Continuous Deployment (or Continuous Delivery)
```

Although often used together,

they solve different problems.

---

# Continuous Integration (CI)

Every time code is pushed,

automatically:

- Install dependencies
- Run linting
- Run tests
- Build the project

If anything fails,

the code should **not** continue to deployment.

Think of CI as an automatic quality gate.

---

# Continuous Deployment (CD)

If CI succeeds,

automatically deploy the application.

Example.

```text
Git Push

↓

Tests Pass

↓

Build Success

↓

Deploy

↓

Production Updated
```

No manual SSH.

No manual commands.

---

# Real World Analogy

Imagine an automobile factory.

Every car goes through:

```
Assembly

↓

Inspection

↓

Road Test

↓

Delivery
```

A failed inspection prevents delivery.

CI/CD works the same way.

---

# Manual Deployment

```mermaid
flowchart TD

Push Code

↓

SSH

↓

Pull Code

↓

Install

↓

Build

↓

Restart

↓

Verify
```

---

# Automated Deployment

```mermaid
flowchart TD

Push Code

↓

GitHub Actions

↓

Tests

↓

Build

↓

Deploy

↓

Production
```

One push.

Everything else is automatic.

---

# Why CI/CD Is Important

Without automation:

- Human mistakes
- Forgotten commands
- Inconsistent deployments
- Slow releases
- Difficult rollbacks

With CI/CD:

- Consistent deployments
- Faster releases
- Automated testing
- Better reliability

---

# What is GitHub Actions?

GitHub Actions is GitHub's built-in automation platform.

It executes workflows whenever events occur.

Examples.

```
Push

Pull Request

Release

Schedule

Manual Trigger
```

---

# Workflow File

Every workflow lives inside.

```text
.github/

└── workflows/

    └── deploy.yml
```

GitHub automatically detects these files.

---

# Basic Workflow

```yaml
name: Node CI

on:

  push:

    branches:

      - main

jobs:

  build:

    runs-on: ubuntu-latest

    steps:

      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4

        with:

          node-version: 22

      - run: npm install

      - run: npm test

      - run: npm run build
```

Every push to `main` runs this workflow.

---

# Understanding the Workflow

Let's examine each section.

---

## name

```yaml
name: Node CI
```

Displayed inside GitHub Actions.

---

## on

```yaml
on:

  push
```

Determines **when** the workflow runs.

Other examples.

```
pull_request

workflow_dispatch

schedule
```

---

## jobs

A workflow contains one or more jobs.

Example.

```yaml
jobs:

  build

  deploy
```

Jobs can run sequentially or in parallel.

---

## runs-on

```yaml
runs-on: ubuntu-latest
```

GitHub creates a temporary Ubuntu virtual machine.

Everything executes there.

---

## steps

Each step performs one task.

Example.

```
Checkout

↓

Install

↓

Test

↓

Build
```

---

# Checking Out Code

```yaml
- uses: actions/checkout@v4
```

Downloads the repository.

Without this,

GitHub Actions has no project files.

---

# Installing Node.js

```yaml
- uses: actions/setup-node@v4

  with:

    node-version: 22
```

Installs Node.js.

---

# Installing Dependencies

```yaml
- run: npm install
```

Equivalent to running it locally.

---

# Running Tests

```yaml
- run: npm test
```

If tests fail,

the workflow stops.

Deployment never begins.

---

# Building

```yaml
- run: npm run build
```

Confirms production builds successfully.

---

# CI Pipeline

```mermaid
flowchart TD

Push

↓

Checkout

↓

Install

↓

Test

↓

Build

↓

Success
```

If any step fails,

everything stops.

---

# Deployment Job

After CI succeeds,

deploy.

```yaml
deploy:

  needs: build
```

The deployment job waits until the build job succeeds.

---

# Connecting to the Server

Deployments usually occur over SSH.

GitHub Actions connects to the production server using an SSH key.

Typical deployment sequence.

```text
SSH

↓

git pull

↓

npm install

↓

npm run build

↓

pm2 restart
```

This can be executed through a deployment action or a custom SSH command.

---

# GitHub Secrets

Never store passwords inside workflow files.

Wrong.

```yaml
password: mypassword123
```

Correct.

GitHub Repository

↓

Settings

↓

Secrets and Variables

↓

Actions

↓

Secrets

Examples.

```
SERVER_HOST

SERVER_USER

SSH_PRIVATE_KEY

DATABASE_URL

JWT_SECRET
```

The workflow reads them securely.

---

# Deployment Flow

```mermaid
sequenceDiagram

participant Developer

participant GitHub

participant Actions

participant Server

Developer->>GitHub: git push

GitHub->>Actions: Trigger Workflow

Actions->>Actions: Install

Actions->>Actions: Test

Actions->>Actions: Build

Actions->>Server: SSH

Server->>Server: Deploy

Server-->>Developer: Success
```

---

# Branch Protection

Most teams never deploy directly from feature branches.

Typical flow.

```text
feature/login

↓

Pull Request

↓

Code Review

↓

main

↓

Production
```

CI runs before merging.

CD runs after merging.

---

# Manual Approval

Many production pipelines require approval.

Example.

```text
Build

↓

QA Approval

↓

Deploy
```

This prevents accidental deployments.

---

# Rollback Strategy

Suppose deployment succeeds,

but production breaks.

Rollback options.

- Revert the commit.
- Redeploy the previous release.
- Restore the previous Docker image.
- Restore the previous artifact.

A deployment pipeline should always include a recovery strategy.

---

# Notifications

Most CI/CD pipelines notify teams.

Examples.

- Slack
- Microsoft Teams
- Email
- Discord

Typical notification.

```
Deployment Successful

Version 2.4.1

Production
```

---

# CI/CD with Docker

Modern workflows often build Docker images.

```mermaid
flowchart LR

Push

-->

Tests

-->

Build Docker Image

-->

Push Registry

-->

Production Server

-->

Run Container
```

This avoids rebuilding directly on the production server.

---

# Common Production Mistakes

## Deploying Without Tests

Never skip automated testing.

---

## Hardcoding Secrets

Secrets belong in GitHub Secrets,

not in Git.

---

## Deploying Every Branch

Only trusted branches should deploy to production.

---

## Ignoring Failed Workflows

If CI fails,

fix the issue.

Do not bypass the pipeline.

---

# Senior CI/CD Checklist

Before enabling automatic deployment.

- Tests reliable
- Build reproducible
- Secrets configured
- Rollback plan documented
- Monitoring enabled
- Notifications configured
- Branch protection enabled

---

# Common Misconceptions

## "CI/CD Means GitHub Actions"

No.

GitHub Actions is one CI/CD platform.

Others include:

- Jenkins
- GitLab CI
- CircleCI
- Azure DevOps
- Bitbucket Pipelines

---

## "Automation Removes Human Responsibility"

Automation reduces repetitive work.

Engineers are still responsible for designing safe pipelines.

---

## "Every Push Should Deploy to Production"

Not necessarily.

Many teams deploy:

```
feature

↓

Development

↓

Staging

↓

Production
```

Each environment has its own workflow.

---

# Interview Questions

1. What is CI?
2. What is CD?
3. Difference between Continuous Delivery and Continuous Deployment?
4. What is GitHub Actions?
5. Where are workflow files stored?
6. What are GitHub Secrets?
7. Why should tests run before deployment?
8. What does `needs:` do in GitHub Actions?
9. Why use branch protection?
10. How would you design a rollback strategy?

---

# Hands-on Lab

1. Create a GitHub repository.

2. Create:

```text
.github/workflows/node.yml
```

3. Configure:

- Checkout
- Setup Node.js
- Install dependencies
- Run tests
- Build

4. Push to GitHub.

5. Observe the workflow execution.

6. Add GitHub Secrets.

7. Configure deployment to a test server.

8. Verify the deployment.

9. Introduce a failing test.

10. Confirm that deployment stops automatically.

---

# Summary

In this section, we learned:

- CI validates code automatically after every push.
- CD automates deployments after successful validation.
- GitHub Actions provides workflow automation directly inside GitHub.
- Workflows define jobs, steps, and triggers.
- Secrets protect sensitive credentials.
- Branch protection and automated testing improve deployment safety.
- CI/CD transforms deployment into a repeatable and reliable process.

Our modern deployment pipeline now looks like this:

```mermaid
flowchart LR

Developer

-->

Git Push

-->

GitHub Actions

-->

Tests

-->

Build

-->

Deploy

-->

Production
```

Our application is now:

- Version controlled
- Automatically tested
- Automatically built
- Automatically deployed

We've automated the deployment process.

But production engineering doesn't end after deployment.

Applications still need to be **observed**.

How do you know when the server is running out of memory?

How do you find the root cause of a production error at 2:00 AM?

How do companies monitor uptime, logs, CPU usage, slow APIs, and application health?

In the next section, we'll explore **Monitoring, Logging, and Observability**, one of the most valuable skills for every backend engineer working in production.