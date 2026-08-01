# Section 16: Environment Variables
## Separating Configuration from Code

> **"Good developers write code. Great developers write code that can run in any environment without changing a single line."**

---

# Production Story

It's deployment day.

You've successfully SSH'd into the production server.

You clone the repository.

```bash
git clone https://github.com/company/backend.git
```

Install dependencies.

```bash
npm install
```

Start the application.

```bash
npm start
```

Immediately, it crashes.

```
Error: JWT_SECRET is not defined
```

You fix it.

Start again.

Another error.

```
DATABASE_URL is missing
```

You fix that.

Start again.

```
SMTP_PASSWORD not found
```

One by one, the application keeps failing.

Finally, your Team Lead asks:

> "Did you create the production environment variables?"

At that moment, you realize something.

The code is correct.

The server is healthy.

Node.js is installed.

But the application still can't run.

Why?

Because applications don't just need code.

They need **configuration**.

That's where Environment Variables come in.

---

# Introduction

Imagine your application.

```text
Node.js Application

↓

Database

↓

JWT

↓

Email

↓

Payment Gateway

↓

Cloud Storage
```

Every service requires configuration.

Examples:

- Database URL
- API Keys
- JWT Secret
- SMTP Credentials
- Redis Host
- AWS Access Key

Should these values be hardcoded?

Absolutely not.

---

# The Wrong Approach

Imagine writing this.

```javascript
const db = {
  host: "localhost",
  username: "postgres",
  password: "mypassword123"
};
```

Problems:

- Password exposed
- Cannot change environments
- Committed to Git
- Difficult to maintain

Now imagine deploying to production.

Production database:

```
prod-db.company.com
```

Local database:

```
localhost
```

You'd need to modify the code every time.

This is a terrible design.

---

# What is an Environment Variable?

An Environment Variable is a value that exists **outside your application**.

Instead of storing configuration in code,

the operating system provides it to the application.

Example:

```
DATABASE_URL

↓

postgres://...
```

```
JWT_SECRET

↓

RandomSecretKey
```

Your application simply reads these values.

---

# Real World Analogy

Imagine buying a television.

The TV software is the same worldwide.

Only the settings change.

Examples:

- Language
- Wi-Fi
- Time Zone
- Brightness

The software doesn't change.

The configuration does.

Your application works the same way.

---

# Why Environment Variables Exist

Suppose you have three environments.

```
Development
```

```
Testing
```

```
Production
```

The application code should remain identical.

Only configuration changes.

```mermaid
flowchart LR

Code

--> Development

Code

--> Testing

Code

--> Production
```

One codebase.

Multiple environments.

---

# Development Environment

Example:

```env
PORT=3000

DATABASE_URL=postgres://localhost:5432/dev_db

JWT_SECRET=dev_secret

NODE_ENV=development
```

---

# Production Environment

```env
PORT=8080

DATABASE_URL=postgres://prod-db:5432/company

JWT_SECRET=VeryLongRandomSecret

NODE_ENV=production
```

Notice something important.

The application code is exactly the same.

Only the configuration changes.

---

# The .env File

During local development,

developers commonly store variables inside:

```
.env
```

Example:

```env
PORT=3000

JWT_SECRET=mySecret

DATABASE_URL=postgres://localhost:5432/mydb

EMAIL_USER=admin@example.com

EMAIL_PASSWORD=myPassword
```

---

# Reading Variables in Node.js

Install dotenv.

```bash
npm install dotenv
```

Load it.

```javascript
import dotenv from "dotenv";

dotenv.config();
```

Now access variables.

```javascript
const port = process.env.PORT;
```

Or

```javascript
const secret = process.env.JWT_SECRET;
```

Notice that the values are not hardcoded.

---

# How Environment Variables Work

```mermaid
flowchart LR

EnvFile[".env"]

--> OS[Operating System]

OS

--> Node["Node.js Process"]

Node

--> App[Application Code]
```

The application never reads the file directly.

The operating system exposes the variables.

---

# Common Environment Variables

Node.js

```env
NODE_ENV=production
```

Server

```env
PORT=3000
```

Database

```env
DATABASE_URL=...
```

JWT

```env
JWT_SECRET=...
```

Email

```env
SMTP_HOST=...

SMTP_USER=...

SMTP_PASSWORD=...
```

Cloud

```env
AWS_ACCESS_KEY_ID=...

AWS_SECRET_ACCESS_KEY=...
```

---

# NODE_ENV

One of the most important variables.

Possible values:

```env
development
```

```env
production
```

```env
test
```

Many libraries automatically optimize behavior based on `NODE_ENV`.

---

# Why We Never Commit .env

Imagine pushing this to GitHub.

```env
DATABASE_PASSWORD=SuperSecret

JWT_SECRET=abc123

AWS_SECRET_ACCESS_KEY=...
```

Anyone with repository access now has production credentials.

This is a serious security incident.

Always add:

```
.env
```

to

```
.gitignore
```

---

# .env.example

Professional projects include:

```
.env.example
```

Example:

```env
PORT=

DATABASE_URL=

JWT_SECRET=

SMTP_USER=

SMTP_PASSWORD=
```

Notice that values are empty.

Developers know which variables are required without exposing secrets.

---

# Environment Variables in Production

Here's an important difference.

Most production servers **do not** use `.env` files directly.

Instead,

variables are stored by the operating system or deployment platform.

Example:

Linux

```bash
export PORT=3000
```

Docker

```yaml
environment:

  PORT=3000
```

GitHub Actions

```
Secrets
```

AWS

```
Parameter Store

Secrets Manager
```

Azure

```
App Configuration

Key Vault
```

The concept remains the same.

Only the storage location changes.

---

# Validating Environment Variables

Never assume variables exist.

Example:

```javascript
if (!process.env.JWT_SECRET) {
  throw new Error("JWT_SECRET is missing");
}
```

Many production outages happen because required variables are missing.

Validate them during application startup.

---

# Real Production Example

```mermaid
flowchart LR

Developer

--> Git

Git

--> Server

Server

--> Environment Variables

Environment Variables

--> Node.js

Node.js

--> PostgreSQL
```

Notice that configuration is injected **after deployment**.

The repository never contains production secrets.

---

# Secret Management

Large companies rarely store secrets in `.env`.

Instead, they use dedicated secret managers.

Examples:

- AWS Secrets Manager
- Azure Key Vault
- Google Secret Manager
- HashiCorp Vault

Benefits:

- Encryption
- Access Control
- Audit Logs
- Automatic Rotation

---

# Common Production Mistakes

## Committing .env to Git

One of the most common and dangerous mistakes.

If secrets are committed,

assume they are compromised.

Rotate them immediately.

---

## Different Variable Names

Development

```
DB_URL
```

Production

```
DATABASE_URL
```

The application crashes because it cannot find the expected variable.

Consistency matters.

---

## Missing Validation

Application starts successfully.

Only when a user logs in does it fail because `JWT_SECRET` is undefined.

Always validate configuration during startup.

---

## Sharing Production Secrets

Never send production credentials through:

- Email
- Slack
- WhatsApp
- Screenshots

Use approved secret management systems.

---

# How Senior Engineers Debug Configuration Issues

Typical checklist:

- Does the variable exist?
- Is the variable name correct?
- Is `.env` loaded?
- Is `dotenv.config()` executed first?
- Is the production server using operating system variables instead of `.env`?
- Is the variable available to the running process?
- Was the application restarted after changing environment variables?

Again,

they verify each layer methodically.

---

# Common Misconceptions

## ".env Exists in Every Production Server"

Not necessarily.

Many production environments never use `.env`.

Instead,

they inject variables through infrastructure.

---

## "Environment Variables Are Secure"

Not automatically.

They're safer than hardcoding secrets,

but they still require proper access control.

---

## "Changing .env Updates My Running Application"

Usually not.

Most applications must be restarted to load new values.

---

# Interview Questions

1. What is an Environment Variable?
2. Why shouldn't secrets be hardcoded?
3. What is `.env` used for?
4. Why should `.env` be ignored by Git?
5. What is `.env.example`?
6. What is `process.env`?
7. Why is `NODE_ENV` important?
8. How do you validate required environment variables?
9. How are secrets managed in production?
10. Why should configuration be separated from code?

---

# Hands-on Lab

Create a simple Express application.

Create a `.env` file containing:

```env
PORT=3000

APP_NAME=Deployment Handbook

JWT_SECRET=my-secret

DATABASE_URL=postgres://localhost:5432/demo
```

Read each variable using `process.env`.

Then:

- Delete one variable.
- Validate it during startup.
- Display a meaningful error.
- Create a `.env.example`.
- Add `.env` to `.gitignore`.

This mirrors how professional applications are configured.

---

# Summary

In this section, we learned:

- Environment Variables separate configuration from application code.
- The same codebase can run in development, testing, and production with different configurations.
- Sensitive information should never be hardcoded or committed to Git.
- `.env` is primarily a development convenience.
- Production systems commonly use operating system variables or secret management services.
- Validating required configuration during startup prevents runtime failures.

Our deployment pipeline has now evolved further:

```mermaid
flowchart LR

Developer

--> Git Repository

--> Linux Server

--> Environment Variables

--> Node.js

--> PostgreSQL
```

At this point, we can:

- Access a production server using SSH.
- Navigate Linux confidently.
- Configure applications securely.

The next question is:

> **Once our Node.js application starts, how do we keep it running 24/7?**

What happens if the server restarts?

What if the application crashes?

Do we manually execute:

```bash
node server.js
```

every time?

Of course not.

In the next section, we'll learn **PM2**, the production process manager that keeps Node.js applications alive, automatically restarts crashed processes, manages logs, supports clustering, and forms the backbone of many real-world deployments.