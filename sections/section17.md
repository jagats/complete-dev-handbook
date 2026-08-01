# Section 17: PM2
## Keeping Your Node.js Application Alive in Production

> **"Starting an application is easy. Keeping it running 24/7 is the real challenge."**

---

# Production Story

It's Monday morning.

You have successfully deployed your Node.js application to an AWS EC2 server.

You SSH into the server.

Start the application.

```bash
node server.js
```

Everything works perfectly.

You close the terminal.

Ten minutes later.

Your Team Lead messages you.

> "Production is down."

You reconnect to the server.

The application isn't running anymore.

The only thing you did was close the terminal.

You restart it.

```bash
node server.js
```

Everything works again.

A few hours later.

A bug causes the application to crash.

```
TypeError: Cannot read property 'id' of undefined

Application exited with code 1
```

Now the website is down again.

Someone has to SSH into the server and manually restart it.

Your Team Lead smiles and asks:

> "Do you know why we use PM2?"

That's when you realize something.

Running a Node.js application is easy.

Keeping it alive automatically is a completely different problem.

---

# Introduction

Until now, our deployment workflow looks like this.

```mermaid
flowchart LR

Developer

--> Git

--> Linux Server

--> Environment Variables

--> Node.js
```

The application is running using:

```bash
node server.js
```

This is perfectly fine during development.

It is **not** suitable for production.

---

# Why "node server.js" Is Not Enough

Let's understand what actually happens.

You execute:

```bash
node server.js
```

Linux creates a process.

```mermaid
flowchart LR

Terminal

--> Node Process

--> Application
```

Now imagine you close the terminal.

The process receives a signal.

It exits.

Your application stops.

---

# Problems with Running Node Directly

If you use:

```bash
node server.js
```

Problems include:

- Stops when terminal closes
- Doesn't restart after a crash
- Doesn't restart after server reboot
- No centralized log management
- Difficult to monitor
- Difficult to run multiple instances

Clearly,

we need something better.

---

# What is PM2?

PM2 is a **Production Process Manager** for Node.js applications.

Its responsibilities include:

- Starting applications
- Restarting crashed applications
- Running applications in the background
- Managing logs
- Monitoring CPU and memory
- Running multiple instances
- Restarting applications after server reboot

Think of PM2 as a supervisor.

It watches your application continuously.

---

# Real World Analogy

Imagine a security guard.

If an employee faints,

the guard immediately calls for help.

If someone leaves the gate open,

the guard closes it.

The guard continuously watches the building.

PM2 behaves similarly.

```text
Node.js Application

↓

PM2 Supervisor

↓

Linux Server
```

If the application stops,

PM2 immediately restarts it.

---

# Installing PM2

Install globally.

```bash
npm install -g pm2
```

Verify installation.

```bash
pm2 -v
```

---

# Starting an Application

Instead of:

```bash
node server.js
```

Use:

```bash
pm2 start server.js
```

PM2 creates and manages the process.

---

# PM2 Process Lifecycle

```mermaid
flowchart LR

PM2

--> Node Process

Node Process

--> Application

Application

--> Crash

Crash

--> PM2

PM2

--> Restart Application
```

Notice something important.

The restart happens automatically.

No human intervention is required.

---

# Running in the Background

Once started,

you can safely close your SSH session.

```bash
exit
```

Your application continues running.

Because PM2,

not your terminal,

owns the process.

---

# Viewing Running Applications

```bash
pm2 list
```

Example

```text
id

name

status

cpu

memory
```

You immediately know:

- Which apps are running
- Which apps are stopped
- Resource usage

---

# Viewing Logs

Logs are critical for debugging.

View live logs.

```bash
pm2 logs
```

Logs for one application.

```bash
pm2 logs backend
```

This is similar to:

```bash
tail -f
```

but integrated with PM2.

---

# Restarting an Application

```bash
pm2 restart backend
```

or

```bash
pm2 restart 0
```

PM2 gracefully restarts the application.

Useful after:

- Deployments
- Environment variable changes
- Configuration updates

---

# Stopping an Application

```bash
pm2 stop backend
```

The process stops,

but PM2 still remembers it.

---

# Starting Again

```bash
pm2 start backend
```

No need to specify the entry file again.

---

# Deleting a Process

Remove it completely.

```bash
pm2 delete backend
```

---

# Process Information

```bash
pm2 show backend
```

Displays:

- PID
- Status
- Uptime
- Restart Count
- CPU Usage
- Memory Usage
- Script Path
- Environment Variables

Very useful during production debugging.

---

# Monitoring

Run:

```bash
pm2 monit
```

Real-time dashboard.

Displays:

- CPU
- Memory
- Event Loop
- Logs

This is often the first screen senior engineers check.

---

# Automatic Restart

Suppose the application crashes.

```text
Application

↓

Unhandled Exception

↓

Exit Code 1
```

PM2 detects it immediately.

```mermaid
sequenceDiagram

participant PM2

participant Node

PM2->>Node: Start Application

Node-->>PM2: Crash

PM2->>Node: Restart
```

Users experience minimal downtime.

---

# Server Reboot Problem

Imagine AWS restarts your EC2 instance.

Everything stops.

Without PM2,

you must SSH into the server.

Run:

```bash
node server.js
```

again.

This isn't practical.

---

# Startup Script

Generate startup configuration.

```bash
pm2 startup
```

PM2 prints a command.

Run it.

Then save the process list.

```bash
pm2 save
```

Now,

whenever the server reboots,

PM2 automatically starts your applications.

---

# Naming Applications

Instead of:

```bash
pm2 start server.js
```

Use:

```bash
pm2 start server.js --name backend
```

Now commands become clearer.

```bash
pm2 restart backend

pm2 logs backend

pm2 stop backend
```

---

# Running Multiple Applications

Example.

```mermaid
flowchart LR

PM2

--> Backend API

PM2

--> Admin Panel

PM2

--> Worker Process
```

PM2 can manage all of them simultaneously.

---

# Ecosystem Configuration File

Instead of long commands,

professional teams often use:

```
ecosystem.config.js
```

Example:

```javascript
module.exports = {
  apps: [
    {
      name: "backend",
      script: "./dist/server.js",
      instances: 1,
      exec_mode: "fork"
    }
  ]
};
```

Start using:

```bash
pm2 start ecosystem.config.js
```

This keeps deployment consistent.

---

# Cluster Mode

Suppose your server has:

```
8 CPU Cores
```

Running only one Node.js process uses only one core effectively.

PM2 can create multiple processes.

```mermaid
flowchart LR

PM2

--> Instance 1

PM2

--> Instance 2

PM2

--> Instance 3

PM2

--> Instance 4
```

Each process handles requests independently.

---

# Cluster Mode Command

```bash
pm2 start server.js -i max
```

Meaning:

Use all available CPU cores.

This increases throughput significantly for CPU-bound workloads and improves overall utilization.

---

# PM2 and Nginx

Production architecture usually looks like this.

```mermaid
flowchart LR

Users

--> Nginx

--> PM2

--> Node.js
```

Nginx receives traffic.

PM2 ensures Node.js is always running.

---

# Real Production Deployment

```mermaid
flowchart LR

Git Pull

--> npm install

--> npm run build

--> pm2 restart backend

--> Users
```

Most deployment scripts finish with:

```bash
pm2 restart
```

---

# Common Production Mistakes

## Running Both Node and PM2

Do not run:

```bash
node server.js
```

and

```bash
pm2 start server.js
```

at the same time.

Only PM2 should manage the application.

---

## Forgetting pm2 save

After a reboot,

applications disappear.

Always execute:

```bash
pm2 save
```

after configuring startup.

---

## Ignoring Restart Count

If PM2 keeps restarting the application,

don't celebrate.

Something is crashing repeatedly.

Investigate the root cause.

---

## Using Generic Names

Instead of:

```
app
```

Prefer:

```
backend-api

payment-service

notification-worker
```

Clear names improve operations.

---

# How Senior Engineers Debug PM2 Issues

Typical investigation:

- Is PM2 running?
- Is the application online?
- What do the logs show?
- Is restart count increasing?
- Is memory usage growing?
- Is CPU usage abnormal?
- Was the application restarted after deployment?
- Is the correct environment loaded?

Again,

they gather evidence before making changes.

---

# Common Misconceptions

## "PM2 Fixes Bugs"

No.

PM2 restarts crashed applications.

It doesn't fix application logic.

---

## "PM2 Replaces Docker"

No.

PM2 manages Node.js processes.

Docker manages containers.

They solve different problems and are often used together.

---

## "PM2 Eliminates Downtime"

Not entirely.

It reduces downtime by restarting processes quickly,

but true zero-downtime deployments require additional techniques.

---

# Interview Questions

1. What is PM2?
2. Why shouldn't we use `node server.js` in production?
3. What happens when a Node.js process crashes under PM2?
4. What is the purpose of `pm2 save`?
5. Why is `pm2 startup` required?
6. What does `pm2 monit` display?
7. What is Cluster Mode?
8. What does `-i max` do?
9. What is an ecosystem configuration file?
10. How does PM2 differ from Docker?

---

# Hands-on Lab

Create a simple Express application.

Practice the following:

1. Install PM2.

2. Start the application.

```bash
pm2 start server.js --name backend
```

3. View running processes.

```bash
pm2 list
```

4. View logs.

```bash
pm2 logs backend
```

5. Restart the application.

```bash
pm2 restart backend
```

6. Stop it.

```bash
pm2 stop backend
```

7. Start it again.

8. Configure startup.

```bash
pm2 startup

pm2 save
```

9. Reboot the server.

Verify that the application starts automatically.

---

# Summary

In this section, we learned:

- Running `node server.js` is suitable for development but not for production.
- PM2 is a production process manager for Node.js applications.
- PM2 automatically restarts crashed applications.
- Applications continue running even after closing the SSH session.
- PM2 provides centralized process management, logging, monitoring, and startup automation.
- Cluster Mode allows Node.js to utilize multiple CPU cores.
- PM2 is a fundamental part of many production Node.js deployments.

Our deployment pipeline now looks like this:

```mermaid
flowchart LR

Developer

--> Git

--> Linux Server

--> Environment Variables

--> PM2

--> Node.js
```

Our application is now reliable.

It survives crashes.

It survives server reboots.

But one major problem remains.

Users still have to access it using:

```text
http://SERVER_IP:3000
```

That's not how production websites work.

Users expect:

```text
https://example.com
```

How does a domain know where your server is?

How does traffic arriving on **Port 80** or **443** reach your Node.js application running on **Port 3000**?

How do we serve multiple applications from a single server?

In the next section, we'll configure **Nginx** as a reverse proxy and connect everything together into a real production architecture.