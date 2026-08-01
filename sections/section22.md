# Section 22: PostgreSQL in Production
## Running and Managing Your Production Database Safely

> **"Your application can be redeployed in minutes. Your production database contains years of business data. Treat it accordingly."**

---

# Production Story

Your Node.js application is live.

Users are registering.

Orders are being placed.

Payments are flowing.

Everything looks perfect.

Then one morning, a developer accidentally runs:

```sql
DELETE FROM users;
```

without a `WHERE` clause.

Within seconds,

every user account disappears.

The application is still online.

Nginx is running.

PM2 is healthy.

Node.js has no errors.

But the business has effectively stopped.

Your Team Lead asks one question.

> "Do we have a backup?"

Silence.

That's the day every backend engineer realizes:

Your application can always be redeployed.

Your production data cannot.

---

# Introduction

So far, our deployment architecture looks like this.

```mermaid
flowchart LR

Users

--> HTTPS

--> Nginx

--> PM2

--> Node.js

--> PostgreSQL
```

We've spent many chapters deploying the application.

Now it's time to focus on the most valuable part of the system:

**The Database**

---

# Why the Database Is Different

Suppose your application crashes.

You can redeploy.

Suppose your server fails.

You can launch another EC2 instance.

Suppose your database is lost.

```
Customers

Orders

Payments

Invoices

Products

Everything disappears.
```

This is why database management is one of the highest responsibilities of a backend engineer.

---

# Development vs Production Database

Development

```
localhost

↓

Sample Data
```

Production

```
Real Customers

↓

Real Business Data
```

Mistakes in development are learning opportunities.

Mistakes in production can have serious business consequences.

---

# Where Should PostgreSQL Run?

There are three common approaches.

---

## Option 1: Same Server

```mermaid
flowchart LR

Nginx

--> Node.js

--> PostgreSQL
```

Advantages

- Easy setup
- Low cost
- Good for small applications

Disadvantages

- Application and database compete for CPU and memory.
- A server failure affects everything.

---

## Option 2: Separate Database Server

```mermaid
flowchart LR

Application_Server

--> PostgreSQL_Server
```

Advantages

- Better performance
- Easier scaling
- Improved isolation

This is common for medium to large applications.

---

## Option 3: Managed Database

Examples

- Amazon RDS
- Azure Database for PostgreSQL
- Google Cloud SQL

```mermaid
flowchart LR

Application

--> Managed PostgreSQL
```

Advantages

- Automatic backups
- Automatic updates
- High availability
- Monitoring
- Disaster recovery

This is the preferred approach for many production systems.

---

# Installing PostgreSQL (Ubuntu)

```bash
sudo apt update

sudo apt install postgresql postgresql-contrib
```

Check status.

```bash
sudo systemctl status postgresql
```

---

# Connecting to PostgreSQL

Switch to the postgres user.

```bash
sudo -i -u postgres
```

Open PostgreSQL.

```bash
psql
```

---

# Creating a Database

```sql
CREATE DATABASE production_db;
```

---

# Creating a User

Never use the default superuser for your application.

```sql
CREATE USER app_user
WITH PASSWORD 'StrongPassword';
```

---

# Grant Permissions

```sql
GRANT ALL PRIVILEGES
ON DATABASE production_db
TO app_user;
```

Your application should connect using `app_user`, not `postgres`.

---

# Connection String

Example

```env
DATABASE_URL=

postgresql://app_user:password@localhost:5432/production_db
```

Node.js connects using this URL.

---

# Environment Variables

Never hardcode database credentials.

Correct

```env
DATABASE_URL=postgresql://...
```

Incorrect

```javascript
const password = "admin123";
```

Always keep credentials outside the source code.

---

# Database Migrations

Imagine Version 1.

```
Users Table
```

Version 2 introduces:

```
Phone Number
```

How do you update production?

Never edit tables manually.

Use migrations.

---

# Prisma Example

Generate migration.

```bash
npx prisma migrate dev
```

Deploy migration.

```bash
npx prisma migrate deploy
```

Notice the difference.

Development

```
migrate dev
```

Production

```
migrate deploy
```

---

# Deployment Order

When a schema change is involved.

```mermaid
flowchart TD

Git Pull

↓

npm install

↓

Run Migrations

↓

Build

↓

Restart PM2
```

Running migrations after restarting the application can cause runtime failures if the new code expects schema changes.

---

# Backups

A backup is a copy of your database that can be restored later.

Without backups,

recovery becomes nearly impossible.

---

# Creating a Backup

```bash
pg_dump production_db > backup.sql
```

This exports the database.

---

# Restoring a Backup

```bash
psql production_db < backup.sql
```

Always test restores.

A backup you cannot restore is not a reliable backup.

---

# Automated Backups

Production systems schedule backups.

Example.

```text
Every Day

↓

2:00 AM

↓

Backup Created

↓

Cloud Storage
```

Automation reduces the chance of human error.

---

# High Availability

Large systems often maintain a standby database.

```mermaid
flowchart LR

Primary_DB

--> Replica_DB
```

If the primary database fails,

the replica can take over.

---

# Read Replicas

Some applications receive thousands of read requests.

Instead of overloading one database,

create replicas.

```mermaid
flowchart LR

Node.js

--> Primary

Node.js

--> Read Replica 1

Node.js

--> Read Replica 2
```

Writes go to the primary.

Reads can be distributed across replicas.

---

# Connection Pooling

Every database connection consumes resources.

Imagine.

```
1000 Users

↓

1000 Database Connections
```

Not efficient.

Instead,

use a connection pool.

```mermaid
flowchart LR

Node.js

--> Connection Pool

--> PostgreSQL
```

The pool reuses existing connections.

Benefits

- Better performance
- Lower memory usage
- Faster response times

---

# Prisma Connection Pooling

Prisma manages connection pooling depending on the driver and deployment model.

For serverless environments, external poolers such as PgBouncer are commonly used.

---

# Never Expose PostgreSQL

Default PostgreSQL port.

```
5432
```

Do **not** expose it publicly unless absolutely necessary.

Preferred architecture.

```mermaid
flowchart LR

Internet

X--> PostgreSQL

Node.js

--> PostgreSQL
```

Only your application should communicate with the database.

---

# Security Best Practices

- Use strong passwords.
- Enable firewalls.
- Restrict database access.
- Create separate users for applications.
- Rotate credentials periodically.
- Encrypt backups.
- Never store production credentials in Git.

---

# Common Production Mistakes

## Running Migrations Manually

Always use version-controlled migration tools.

---

## Using the postgres User

Applications should have limited permissions.

Follow the principle of least privilege.

---

## No Backups

One accidental delete can permanently destroy business data.

---

## Exposing Port 5432

Attackers continuously scan the Internet for open database ports.

Restrict access.

---

## Editing Data Directly

Avoid modifying production data manually unless absolutely necessary and approved.

---

# Monitoring PostgreSQL

Useful metrics.

- Active Connections
- Slow Queries
- CPU Usage
- Memory Usage
- Disk Space
- Lock Wait Time
- Replication Status

Monitoring prevents small issues from becoming outages.

---

# Senior Database Checklist

Before deployment.

- Backup completed?
- Migration reviewed?
- Tested on staging?
- Rollback plan ready?
- Enough disk space?
- Connection pool healthy?
- Replica synchronized?
- Credentials secure?

---

# Common Misconceptions

## "The Database Is Just Another Server"

No.

It stores the business itself.

Treat it with greater care than application servers.

---

## "Backups Are Only for Big Companies"

Every production application should have backups.

Even a personal SaaS project.

---

## "One Big Database User Is Enough"

Different services should have separate users with only the permissions they require.

---

# Interview Questions

1. Why should production databases rarely run as the `postgres` user?
2. What is a database migration?
3. Why should migrations be version-controlled?
4. What is a read replica?
5. What is connection pooling?
6. Why are backups important?
7. What is the difference between `migrate dev` and `migrate deploy` in Prisma?
8. Why should Port 5432 not be publicly exposed?
9. What is the advantage of Amazon RDS over self-hosting PostgreSQL?
10. What would you check before deploying a schema migration?

---

# Hands-on Lab

1. Install PostgreSQL.

2. Create:

- Database
- Application user

3. Configure:

```env
DATABASE_URL=...
```

4. Connect your Node.js application.

5. Create a Prisma migration.

6. Deploy the migration.

7. Create a backup.

```bash
pg_dump production_db > backup.sql
```

8. Restore it into a new database.

9. Verify the restored data.

10. Configure a firewall so PostgreSQL is accessible only from your application server.

---

# Summary

In this section, we learned:

- Production databases require different practices than development databases.
- PostgreSQL can run on the same server, a dedicated server, or as a managed service.
- Applications should connect using dedicated users with limited privileges.
- Migrations provide safe, version-controlled schema changes.
- Backups are essential and should be tested regularly.
- Connection pooling improves performance and scalability.
- PostgreSQL should not be exposed directly to the Internet.
- Monitoring, backups, and security are core responsibilities in production.

Our production architecture is now complete:

```mermaid
flowchart LR

Users

--> HTTPS

--> Nginx

--> PM2

--> Node.js

--> PostgreSQL
```

We've built a traditional production deployment stack.

But modern applications are increasingly packaged differently.

Instead of manually installing Node.js, PostgreSQL, and dependencies on every server, many teams package everything into **containers**.

How can we guarantee that the application runs the same way on every machine?

How do we eliminate the classic problem:

> "It works on my machine."

In the next section, we'll introduce **Docker**, the technology that has transformed modern application deployment by making applications portable, reproducible, and environment-independent.