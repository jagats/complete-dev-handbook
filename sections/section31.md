# Section 31: Backup & Disaster Recovery
## Preparing for the Day Everything Goes Wrong

> **"Everyone has a backup strategy. Some people just find out theirs didn't work during an outage."**

> **Suggested reading position:** immediately after Section 22 (PostgreSQL in Production) and Section 30 (Storage & File Uploads).

---

# Production Story

It's 2 AM. Your phone buzzes.

```
ALERT: Database connection refused
```

You SSH into the server. The PostgreSQL data directory is corrupted after a failed disk write during a power interruption at the hosting provider.

You stay calm. You have backups. You go to restore the latest one.

```bash
pg_restore -d company_db backup.sql
```

```
Error: backup.sql not found
```

You check the backup script. It's been silently failing for three weeks — a permissions change broke the cron job, and no one was watching for the failure email that got buried in a spam folder.

Your most recent usable backup is six weeks old.

Six weeks of orders, signups, and user data — gone.

This is not a hypothetical. This is the single most common way companies lose data permanently: not the disaster itself, but discovering during the disaster that the backup strategy was never actually verified.

---

# Introduction

A backup strategy has two halves, and most teams only build one of them:

```text
Backup       — regularly saving a copy of your data
Recovery     — actually restoring from that copy, successfully, under pressure
```

A backup that has never been restored is not a backup — it's an untested assumption.

---

# Real-World Analogy

A fire extinguisher hanging on the wall for ten years, never inspected, might be empty, expired, or broken. It gives a false sense of safety until the moment you actually need it.

A backup is the same. Its value isn't in existing — it's in working when everything else has failed.

---

# What Needs to Be Backed Up

```mermaid
flowchart TD
App["Application Code"] -->|Backed up by Git| Safe1["✅ Already Safe"]
DB[("Database")] --> Backup1["Needs Backup Strategy"]
Files["Uploaded Files"] --> Backup2["Needs Backup Strategy (Section 30 covers durability, not history)"]
Config["Environment Variables / Secrets"] --> Backup3["Needs Secure Backup"]
```

Your application code is already safe — it lives in Git, distributed across every clone. The things that actually need a dedicated backup strategy are:

- **The database** — the highest priority, since it changes constantly and can't be regenerated
- **Uploaded files** — object storage (Section 30) protects against server loss, but not against a user accidentally deleting a file, or a bug that overwrites data
- **Configuration & secrets** — stored securely, separately from the database itself

---

# Database Backup Strategies

## Full Backup (pg_dump)

The simplest approach — a complete snapshot of the database at one point in time.

```bash
pg_dump -U postgres -d company_db -F c -f backup_$(date +%F).sql
```

Restoring:

```bash
pg_restore -U postgres -d company_db backup_2026-07-21.sql
```

**Limitation:** if your last backup ran at midnight and the server fails at 5 PM, you lose everything written since midnight.

## Continuous Archiving (WAL Archiving)

PostgreSQL writes every change to a Write-Ahead Log (WAL) before applying it. By continuously archiving these logs alongside periodic full backups, you can restore to *any specific point in time* — not just the moment of the last full backup.

```text
Full Backup (Sunday) + WAL Logs (every change since Sunday)
        ↓
Restore to: "the exact state at 4:58 PM on Thursday"
```

This is called **Point-in-Time Recovery (PITR)** and is standard practice for production databases handling real user data.

## Managed Database Backups

Managed database services (AWS RDS, DigitalOcean Managed Databases, Supabase) handle this automatically — automated daily snapshots plus continuous WAL archiving, with a restore process through a dashboard rather than manual commands. For most teams, a managed database's built-in backup system is more reliable than a self-maintained cron job.

---

# The 3-2-1 Backup Rule

A widely used standard for backup redundancy:

```text
3 — Keep at least three copies of your data
2 — Store them on two different types of storage
1 — Keep at least one copy off-site (different physical location/provider)
```

Example in practice:

```text
Copy 1: Production database itself
Copy 2: Automated daily backup on the same cloud provider
Copy 3: Weekly backup exported to a different provider (e.g., S3 in a different region)
```

If your hosting provider has a regional outage or a billing issue locks your account, a backup stored *only* with that same provider may be inaccessible exactly when you need it most.

---

# Automating Backups

Manual backups get forgotten. Production backups should run unattended and alert on failure.

```bash
#!/bin/bash
# backup.sh
DATE=$(date +%F)
pg_dump -U postgres -d company_db -F c -f /backups/backup_$DATE.sql

if [ $? -ne 0 ]; then
  curl -X POST "$SLACK_WEBHOOK_URL" -d "{\"text\":\"Backup failed on $DATE\"}"
fi

aws s3 cp /backups/backup_$DATE.sql s3://company-backups/db/
find /backups -mtime +7 -delete
```

Scheduled via cron:

```bash
0 2 * * * /opt/scripts/backup.sh
```

Notice the failure alert — a backup script that fails silently is the exact scenario from the Production Story above.

---

# Disaster Recovery Planning

Backup is the "what" — Disaster Recovery (DR) is the "how" when something actually breaks.

## Recovery Time Objective (RTO)

How long can the business tolerate being down?

```text
RTO: 1 hour → you need automated failover and a rehearsed restore process
RTO: 24 hours → a manual restore from backup may be acceptable
```

## Recovery Point Objective (RPO)

How much data loss is acceptable, measured in time?

```text
RPO: 5 minutes → requires continuous WAL archiving (PITR)
RPO: 24 hours → a nightly full backup may be sufficient
```

These two numbers should be decided *before* an incident, not during one — they determine which backup strategy is actually appropriate for the business.

---

# Testing Restores

The single most skipped step in backup strategy.

```bash
# Periodically, on a separate test server:
pg_restore -U postgres -d test_restore_db backup_latest.sql

# Then verify:
psql -d test_restore_db -c "SELECT COUNT(*) FROM users;"
```

If this hasn't been done recently, there is no way to know the backup actually works. Many teams schedule a quarterly "restore drill" specifically to catch broken backups before an actual disaster does.

---

# Common Mistakes

## Never Testing a Restore

Covered above — a backup that's never been restored is an assumption, not a safety net.

## Backing Up to the Same Server as the Database

If the entire server is lost — disk failure, provider outage, accidental termination — a backup stored on that same disk is lost with it.

## No Alerting on Backup Failure

A cron job that silently stops running can go unnoticed for weeks, as in the Production Story. Every backup script should alert on failure, not just log it.

## Treating Replication as a Backup

A read replica protects against read-traffic overload and some failover scenarios, but it replicates *mistakes* too — if a row is accidentally deleted on the primary, it's deleted on the replica within seconds. Replication is not a substitute for point-in-time backups.

---

# Key Takeaways

- Backup and recovery are two separate disciplines — having backups means nothing if restoring them has never been tested.
- `pg_dump` provides full snapshots; WAL archiving enables point-in-time recovery for minimal data loss.
- Managed database services typically handle backups more reliably than self-maintained scripts.
- The 3-2-1 rule (three copies, two storage types, one off-site) protects against provider-level failures.
- RTO and RPO should be defined in advance — they determine how aggressive your backup strategy needs to be.
- Replication is not a backup strategy; it replicates mistakes as fast as it replicates data.

---

# Interview Questions

1. What's the difference between a backup strategy and a disaster recovery plan?
2. What is Point-in-Time Recovery, and why is a nightly full backup alone insufficient for some businesses?
3. What do RTO and RPO mean, and how do they influence backup design?
4. What is the 3-2-1 backup rule?
5. Why is a database replica not a substitute for backups?
6. Why should backup scripts alert on failure rather than just log it?

---

# Summary

In this section, we learned:

- Data loss is rarely caused by the disaster itself — it's caused by backups that were never verified.
- Full backups, WAL archiving, and managed database snapshots each serve different recovery needs.
- The 3-2-1 rule protects against losing all copies to a single point of failure.
- RTO and RPO turn "we should back things up" into a concrete, testable strategy.
- Restore drills are the only way to know a backup actually works before you need it to.

With durable storage, caching, and a real recovery strategy in place, our system is resilient — but resilience under normal load is different from resilience under *growth*.

> **What happens when traffic doubles? Triples? What happens when one server simply isn't enough anymore?**

In the next section, we'll cover **Scaling Applications**.