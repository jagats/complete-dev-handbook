# Section 33: Production Readiness Checklist
## Are You Actually Ready to Go Live?

> **"Hope is not a deployment strategy."**

> **Suggested reading position:** after Section 27 (Zero-Downtime Deployment Strategies), immediately before Section 28 (Complete End-to-End Walkthrough). This section doesn't introduce new tools — it consolidates everything from Sections 1–32 into a single pre-launch review.

---

# Production Story

The team has been building for three months. The application works. The demo to stakeholders went perfectly.

Launch day is scheduled.

Someone finally asks the question that should have been asked weeks earlier:

> "Are we actually ready for real users?"

Silence.

- Nobody has tested what happens if the database goes down.
- Nobody knows if `.env` secrets were accidentally committed to a public repo months ago.
- Nobody has confirmed the SSL certificate auto-renews (Section 19) — it was set up manually and forgotten.
- Nobody has checked whether the server can handle more than a handful of concurrent users.
- There's no monitoring (Section 26) — if it goes down at 3 AM, the team finds out from angry users on Twitter, not from an alert.

Every individual piece was built correctly. But "does each part work" and "is the whole system ready for production" are different questions — and the second one is usually only asked after something has already broken.

This section exists so that question gets asked *before* launch, not after.

---

# Introduction

This isn't a new technology to learn — it's a consolidated checklist pulling together security, performance, monitoring, and recovery concerns from every section of this handbook. Treat it as the final review before Section 28's end-to-end walkthrough, and as a template to revisit before any major production launch in your own work.

---

# 1. Security

- [ ] `.env` is in `.gitignore` and no secrets exist in Git history (Section 16)
- [ ] All required environment variables are validated at application startup, not discovered at runtime (Section 16)
- [ ] SSL/TLS certificate is installed and **auto-renewal is confirmed working**, not just configured once (Sections 9, 10, 19)
- [ ] HTTP requests are redirected to HTTPS at the Nginx layer (Section 11, 18)
- [ ] Database is not exposed on a public port — only accessible from the application server (Section 22)
- [ ] SSH access uses key-based authentication, not passwords (Section 15)
- [ ] Firewall rules only allow required ports (typically 80, 443, and SSH) — everything else denied by default
- [ ] Dependencies have been checked for known vulnerabilities (`npm audit` or equivalent)
- [ ] Rate limiting is configured at the reverse proxy or application layer (Section 11) to slow down abuse

---

# 2. Configuration & Secrets

- [ ] Production uses different secrets than development (`JWT_SECRET`, database credentials, API keys are not shared between environments)
- [ ] `.env.example` exists and is kept up to date so new team members know what configuration is required (Section 16)
- [ ] Secrets are stored in a proper secret manager for larger teams, not passed around manually (Section 16)
- [ ] `NODE_ENV=production` is actually set — many libraries silently change behavior (verbose logging, debug output) if it isn't

---

# 3. Database

- [ ] Automated backups are running on a schedule, not manually triggered (Section 31)
- [ ] **A restore has actually been tested** — not assumed to work (Section 31)
- [ ] RTO and RPO have been discussed and agreed on for this application (Section 31)
- [ ] Database connection pooling is configured appropriately for expected concurrency (Section 22)
- [ ] Migrations are tracked and reproducible (Section 22), not applied by hand against production

---

# 4. Application Resilience

- [ ] The application is stateless — no session data or uploaded files stored in server memory or local disk (Section 32)
- [ ] Uploaded files are stored in object storage (S3 or equivalent), not the application server's disk (Section 30)
- [ ] PM2 (or equivalent) is configured to automatically restart the app on crash (Section 17)
- [ ] The app has been tested for what happens when the database is temporarily unreachable — does it crash, or degrade gracefully?
- [ ] Health check endpoint exists (e.g. `GET /health`) for the load balancer to detect a failing instance (Section 12)

---

# 5. Performance

- [ ] Frequently-read, rarely-changed data is cached (Redis or equivalent) rather than hitting the database on every request (Section 29)
- [ ] Static assets have appropriate `Cache-Control` headers and cache-busting filenames (Section 29)
- [ ] A CDN is in front of static assets and, where appropriate, API responses (Section 13)
- [ ] Database queries on high-traffic endpoints have been checked for missing indexes
- [ ] The application has been load-tested at a realistic multiple of expected traffic, not just tested with a handful of manual requests

---

# 6. Deployment Process

- [ ] Deployment is scripted or automated (CI/CD), not a manual sequence of remembered commands (Section 21, 25)
- [ ] Deployments use a zero-downtime or rolling strategy — a deploy shouldn't mean a visible outage for users (Section 27)
- [ ] There is a documented, tested rollback procedure if a deployment introduces a critical bug (Section 27)
- [ ] CI runs tests automatically before any deploy is allowed to proceed (Section 25)
- [ ] Secrets used in CI/CD are stored in the platform's secret store (e.g. GitHub Actions Secrets), never hardcoded in workflow files (Section 25)

---

# 7. Monitoring & Observability

- [ ] Application logs are centralized and searchable, not scattered across individual server files (Section 26)
- [ ] Uptime monitoring alerts the team automatically when the application goes down — the team should never learn about an outage from users first
- [ ] Key metrics (response time, error rate, CPU/memory) are visible on a dashboard, not only discoverable by manually SSH-ing in
- [ ] Alert thresholds are configured for critical failures (server down, error rate spike, disk nearly full)
- [ ] On-call ownership is clear — someone specific is responsible for responding when an alert fires

---

# 8. Domain & DNS

- [ ] DNS records point to the correct production server/load balancer (Sections 7, 8, 20)
- [ ] DNS TTL is reasonable — a very high TTL makes emergency DNS changes (e.g., during an incident) slow to take effect
- [ ] Domain registration is not close to expiring, and auto-renewal is enabled where possible

---

# How to Use This Checklist

This is not meant to be completed alone, the night before launch. Treat it as a team review:

```mermaid
flowchart LR
Build["Build Feature"] --> Review["Team Reviews Checklist"]
Review --> Gaps["Identify Gaps"]
Gaps --> Fix["Fix Before Launch"]
Fix --> Launch["Launch with Confidence"]
```

Most items on this list are cheap to fix in isolation (an hour of work) but expensive to discover missing during an actual incident (hours of downtime, lost data, or a security breach). The entire purpose of a readiness checklist is to move that discovery earlier, when it's still just a checkbox and not a crisis.

---

# Common Mistakes

## Treating This as a One-Time Exercise

A checklist reviewed once before launch and never again drifts out of date as the application evolves. New features can quietly reintroduce old problems (a new upload feature that writes to local disk again, for example).

## Confusing "It Hasn't Failed Yet" with "It's Ready"

An untested backup, an unmonitored server, and a manually-issued SSL certificate can all appear completely fine for months — right up until the moment they don't. Absence of failure is not evidence of readiness.

## Skipping Load Testing

Functional correctness ("it works when I click through it") and production readiness ("it works when 5,000 people click through it simultaneously") are different questions. Many production incidents come from features that were correct but were never tested under realistic concurrency.

---

# Key Takeaways

- Production readiness spans security, configuration, database durability, application resilience, performance, deployment process, monitoring, and DNS — not just "does the code work."
- Most readiness gaps are cheap to fix proactively and expensive to discover during an incident.
- Backups, SSL renewal, and monitoring alerts are the three most commonly *assumed*-but-never-verified items — verify, don't assume.
- Readiness review should happen before every major launch, not just the first one.

---

# Interview Questions

1. Why is "the code works" not the same as "the application is production-ready"?
2. What are three things a team commonly assumes are working but never actually verifies?
3. Why does readiness review need to happen repeatedly, not just once before the first launch?
4. What's the difference between functional testing and load testing, and why do both matter?
5. Why is a documented rollback procedure part of readiness, not just deployment?

---

# Summary

In this section, we consolidated everything the handbook has covered — security, configuration, database durability, resilience, performance, deployment, monitoring, and DNS — into a single pre-launch review.

Every checkbox on this list corresponds to a real, specific failure mode covered somewhere earlier in this handbook: a forgotten SSL renewal (Section 19), an untested backup (Section 31), a stateful session breaking horizontal scaling (Section 32), a silent secret leak (Section 16).

Individually, none of these are complicated. Together, reviewed deliberately before launch, they're the difference between a team that discovers problems in a checklist and a team that discovers them during an outage.

With this checklist in hand, we're ready for the final section: a complete, start-to-finish walkthrough of taking an application from a local codebase to a fully deployed, monitored, production system.