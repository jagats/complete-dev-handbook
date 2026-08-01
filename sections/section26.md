# Section 26: Monitoring, Logging & Observability
## Knowing What's Happening in Production Before Your Users Tell You

> **"Deployment is not the finish line. It's the beginning of operating your software."**

---

# Production Story

It's 2:13 AM.

Your phone rings.

A customer says:

> "The website is down."

You immediately SSH into the production server.

The application is running.

```bash
pm2 list
```

```
Status

online
```

Nginx is running.

```bash
systemctl status nginx
```

```
Active: running
```

CPU usage is normal.

Memory usage is normal.

Nothing looks wrong.

Yet customers still cannot log in.

Now what?

Without monitoring,

you're guessing.

Without logs,

you're blind.

Without observability,

you're debugging in the dark.

This is why every mature engineering team invests heavily in monitoring.

---

# Introduction

Until now, we've built a production-ready application.

```mermaid
flowchart LR

Users

-->

Internet

-->

DNS

-->

HTTPS

-->

Nginx

-->

PM2

-->

Node.js

-->

PostgreSQL
```

Everything works.

But production isn't just about making software run.

It's about **knowing when something goes wrong.**

---

# Three Pillars of Observability

Modern production systems rely on three things.

```mermaid
flowchart TD

Observability

-->

Logs

Observability

-->

Metrics

Observability

-->

Tracing
```

Together,

they answer different questions.

---

# Logs

Question answered:

> **What happened?**

Example

```
User Logged In

Payment Failed

Database Connection Lost

Server Started
```

Logs record events.

---

# Metrics

Question answered:

> **How is the system behaving?**

Examples

```
CPU Usage

Memory Usage

Requests Per Second

Database Connections

Response Time
```

Metrics measure numbers over time.

---

# Tracing

Question answered:

> **Where did the request spend its time?**

Example.

```
API

↓

Redis

↓

PostgreSQL

↓

External Payment API
```

Tracing follows one request across multiple services.

---

# Monitoring vs Logging

Many developers confuse these.

Monitoring

```
CPU

Memory

Disk

Network

Uptime
```

Logging

```
Errors

Warnings

Requests

Exceptions
```

Monitoring tells you **something is wrong.**

Logs explain **why.**

---

# Application Logs

Node.js should log important events.

Good examples.

```text
Application Started

User Registered

Payment Completed

Email Sent
```

Avoid logging sensitive information like passwords or full authentication tokens.

---

# Logging Levels

Most production applications use different log levels.

```
INFO

WARN

ERROR

DEBUG
```

Let's understand each.

---

## INFO

Normal application activity.

Example.

```
Server Started

Listening on Port 3000
```

---

## WARN

Unexpected,

but application still works.

Example.

```
Redis Connection Slow
```

---

## ERROR

Something failed.

Example.

```
Database Connection Lost
```

Errors require investigation.

---

## DEBUG

Detailed information.

Useful during development.

Often disabled in production.

---

# Structured Logging

Instead of.

```
User Login
```

Use structured logs.

```json
{
  "level":"INFO",
  "userId":12,
  "endpoint":"/login",
  "responseTime":142
}
```

Structured logs are much easier to search and analyze.

---

# PM2 Logs

View logs.

```bash
pm2 logs
```

One application.

```bash
pm2 logs backend
```

Useful for:

- Startup errors
- Runtime exceptions
- Unexpected restarts

---

# Nginx Logs

Access Log.

```bash
tail -f /var/log/nginx/access.log
```

Shows:

- Every request
- Status codes
- Client IP
- Request path

---

Error Log.

```bash
tail -f /var/log/nginx/error.log
```

Shows:

- Reverse proxy failures
- SSL errors
- Configuration issues

---

# Docker Logs

Containers produce logs too.

```bash
docker logs backend
```

Live logs.

```bash
docker logs -f backend
```

---

# Database Logs

PostgreSQL logs:

- Slow queries
- Authentication failures
- Deadlocks
- Connection issues

Database logs are often the first place to investigate performance problems.

---

# Centralized Logging

Large applications don't SSH into servers to read logs.

Instead,

everything flows into one place.

```mermaid
flowchart LR

Node.js

-->

Log Platform

Nginx

-->

Log Platform

PostgreSQL

-->

Log Platform

Docker

-->

Log Platform
```

Popular platforms.

- ELK Stack
- Grafana Loki
- Datadog
- Splunk

---

# Metrics

Logs explain events.

Metrics explain trends.

Example.

```
CPU

↓

20%

↓

45%

↓

90%

↓

100%
```

A graph immediately reveals abnormal behavior.

---

# Important Application Metrics

Backend engineers commonly monitor.

- CPU
- Memory
- Disk Usage
- Network Traffic
- Requests Per Second
- Error Rate
- Average Response Time
- Active Users
- Database Connections

---

# Health Checks

Every production API should expose a health endpoint.

Example.

```
GET /health
```

Response.

```json
{
  "status":"UP"
}
```

Load balancers and monitoring systems use this endpoint to determine whether the application is healthy.

---

# Liveness vs Readiness

Modern deployments distinguish between two checks.

**Liveness**

"Is the application running?"

**Readiness**

"Is the application ready to receive traffic?"

Example.

Application started,

but PostgreSQL is still connecting.

Liveness:

```
Healthy
```

Readiness:

```
Not Ready
```

This distinction is especially important in Kubernetes.

---

# Uptime Monitoring

Suppose your application crashes.

How will you know?

Monitoring services periodically check your application.

Example.

```
Every Minute

↓

GET /health

↓

200 OK
```

If the check fails,

alerts are sent.

Popular tools.

- UptimeRobot
- Better Stack
- Pingdom

---

# Alerting

Monitoring without alerts is incomplete.

Example.

```
CPU > 90%

↓

Send Slack Alert
```

```
Server Down

↓

Send Pager Alert
```

The goal is to detect problems before customers report them.

---

# Dashboards

Monitoring platforms display metrics visually.

Example dashboard.

```text
CPU

Memory

Response Time

Requests

Database

Errors
```

One screen provides a complete overview of system health.

---

# Prometheus

Prometheus collects metrics.

Example.

```
Requests

CPU

Memory

Latency
```

It stores time-series data.

---

# Grafana

Grafana visualizes metrics.

Prometheus collects.

Grafana displays.

Together,

they are one of the most common monitoring stacks.

---

# Sentry

Metrics cannot tell you why a function crashed.

Sentry captures:

- Stack traces
- Exceptions
- User context
- Release versions

When production crashes,

Sentry often provides the exact line number.

---

# OpenTelemetry

Modern distributed systems often use OpenTelemetry for collecting:

- Logs
- Metrics
- Traces

It provides a vendor-neutral observability standard.

---

# Request Lifecycle

```mermaid
sequenceDiagram

participant User

participant Nginx

participant Node

participant PostgreSQL

participant Logger

User->>Nginx: Request

Nginx->>Node: Forward

Node->>PostgreSQL: Query

PostgreSQL-->>Node: Result

Node->>Logger: Log Response

Node-->>User: Response
```

Every stage can generate logs and metrics.

---

# Common Production Mistakes

## Logging Passwords

Never log:

- Passwords
- Credit Card Numbers
- JWT Secrets
- API Keys

Logs are often accessible by multiple teams.

---

## Logging Too Little

"No logs" makes debugging nearly impossible.

---

## Logging Too Much

Excessive logs increase storage costs and make important events harder to find.

---

## Ignoring Alerts

An alert is only useful if someone responds to it.

---

# Senior Monitoring Checklist

Before production.

- Health endpoint available
- Structured logging enabled
- Error tracking configured
- Metrics dashboard created
- Alert thresholds defined
- Uptime monitoring enabled
- Log retention policy defined
- Backup monitoring configured

---

# Common Misconceptions

## "PM2 Logs Are Enough"

PM2 logs are useful,

but they don't replace centralized logging.

---

## "CPU Is Low, So Everything Is Fine"

Applications can fail due to:

- Database issues
- DNS failures
- External APIs
- Disk exhaustion

CPU is only one metric.

---

## "Monitoring Starts After Production"

Monitoring should be designed before production goes live.

---

# Interview Questions

1. What are the three pillars of observability?
2. Difference between monitoring and logging?
3. What is structured logging?
4. Why should applications expose `/health`?
5. Difference between liveness and readiness?
6. What is Prometheus?
7. What is Grafana?
8. What is Sentry?
9. Why shouldn't passwords appear in logs?
10. What metrics would you monitor for a Node.js API?

---

# Hands-on Lab

1. Add a `/health` endpoint.

2. Configure structured logging.

3. Start the application with PM2.

4. Generate logs.

5. View:

```bash
pm2 logs
```

6. View Nginx access logs.

7. Simulate an application error.

8. Observe the logs.

9. Install Grafana and Prometheus in a local Docker Compose environment.

10. Create a dashboard showing:

- CPU
- Memory
- Requests
- Response Time

---

# Summary

In this section, we learned:

- Monitoring tells us when something is wrong.
- Logging helps explain why it happened.
- Tracing follows requests across multiple services.
- Structured logging improves searchability and analysis.
- Health endpoints support automated monitoring.
- Dashboards and alerts provide visibility into production systems.
- Tools like Prometheus, Grafana, Sentry, and OpenTelemetry are widely used in modern backend systems.

Our production architecture now includes observability:

```mermaid
flowchart LR

Users

-->

Nginx

-->

Node.js

-->

PostgreSQL

Node.js

-->

Logs

Node.js

-->

Metrics

Node.js

-->

Tracing

Logs

-->

Observability Platform

Metrics

-->

Observability Platform

Tracing

-->

Observability Platform
```

At this stage, your application is:

- Secure
- Automated
- Monitored
- Observable

But one final challenge remains.

How do companies like Amazon, Netflix, or Google deploy new versions **without taking the application offline**?

How can you release a new version while thousands of users are actively using the current one?

How do you roll back instantly if something goes wrong?

In the next section, we'll explore **Zero-Downtime Deployment Strategies**, including **Rolling Deployments**, **Blue-Green Deployments**, **Canary Releases**, and **Feature Flags**. These techniques are the hallmark of mature production systems.