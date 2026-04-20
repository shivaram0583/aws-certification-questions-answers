# Amazon Aurora

## What it is
Amazon Aurora is a fully managed relational database engine built by AWS that is compatible with MySQL and PostgreSQL. It combines the performance and availability of high-end commercial databases with the simplicity and cost-effectiveness of open-source databases. Aurora is part of the Amazon RDS family but uses a purpose-built, cloud-native storage architecture.

## Category
Database — Relational (SQL)

## Core use case
High-performance relational database workloads requiring high availability and scalability — enterprise applications, SaaS platforms, e-commerce backends where MySQL or PostgreSQL compatibility is needed.

## Key features
- **MySQL and PostgreSQL compatible** — existing MySQL/PostgreSQL apps work with Aurora with minimal or no changes
- **Performance:** up to **5x throughput of MySQL** and **3x throughput of PostgreSQL**
- **Storage:** automatically replicates **6 copies of data across 3 AZs**
- **Auto-scaling storage** — starts at 10 GB, scales up to 128 TB automatically
- **Up to 15 read replicas** (vs. 5 for standard RDS MySQL) with sub-10ms replication lag
- **Aurora Serverless** — auto-scales compute capacity up and down based on demand; pay per ACU-second; ideal for unpredictable/intermittent workloads
- **Aurora Global Database** — spans multiple AWS regions for low-latency global reads and disaster recovery (<1 second replication)
- **Continuous backup to S3** — automatic, incremental backups with point-in-time recovery
- **Automatic failover** — if the primary instance fails, a read replica is promoted (typically <30 seconds)
- **Fully managed** by RDS — patching, backups, monitoring handled by AWS

## Pricing model
- **Pay per instance hour** (on-demand or reserved)
- **Storage:** charged per GB-month of storage used + I/O requests
- **Aurora Serverless:** pay per ACU (Aurora Capacity Unit) per second — true pay-for-what-you-use
- **Backups:** free up to the total size of your database; additional backup storage charged per GB
- More expensive than standard RDS MySQL/PostgreSQL, but significantly cheaper than commercial databases (Oracle, SQL Server)
- **No free tier** for Aurora (use standard RDS for free tier)

## Security/compliance angle
- **Encryption at rest** using AWS KMS (must be enabled at creation)
- **Encryption in transit** using SSL/TLS
- **VPC isolation** — runs inside your VPC, controlled by security groups
- **IAM-based authentication** — authenticate with IAM instead of passwords
- **Automated backups** and snapshots encrypted by default if DB is encrypted
- Supports **audit logging** for compliance
- Falls under AWS **shared responsibility** — AWS manages the engine, you manage access and data

## Common exam traps
- Aurora is **NOT open source** — it's AWS-proprietary but **compatible** with MySQL/PostgreSQL
- Aurora is **NOT in the free tier** — if the question says free tier relational DB, it's standard RDS (MySQL, PostgreSQL, MariaDB)
- **6 copies across 3 AZs** — a frequently tested fact
- **Aurora Serverless** is for variable/unpredictable workloads; standard Aurora is for steady workloads
- Don't confuse Aurora with DynamoDB — Aurora is relational (SQL), DynamoDB is NoSQL
- Aurora is **part of RDS** family but has its own architecture
- **15 read replicas** is an Aurora-specific advantage over standard RDS (which supports 5)

## Compare with

| Feature | Aurora | RDS (standard) | DynamoDB |
|---|---|---|---|
| Type | Relational (SQL) | Relational (SQL) | NoSQL (key-value) |
| Engine | MySQL/PostgreSQL compatible | MySQL, PostgreSQL, MariaDB, Oracle, SQL Server | Proprietary |
| Replication | 6 copies / 3 AZs | Multi-AZ standby | Multi-AZ (automatic) |
| Read replicas | Up to 15 | Up to 5 | N/A (DAX for caching) |
| Serverless option | Yes (Aurora Serverless) | No | Yes (on-demand mode) |
| Performance | 5x MySQL, 3x PostgreSQL | Standard engine perf | Single-digit ms latency |
| Free tier | No | Yes (750 hrs/month) | Yes (25 GB) |

## Example scenario
> A company is migrating a high-traffic MySQL application to AWS and needs high availability, automatic failover, and the ability to scale reads with minimal application changes. → **Amazon Aurora (MySQL compatible)** — 5x performance, 6 copies across 3 AZs, up to 15 read replicas, automatic failover.

## Quick memory hook
**Aurora = "Super-RDS."** MySQL/PostgreSQL compatible, AWS-built. Remember: **5x MySQL, 3x PostgreSQL, 6 copies, 3 AZs, 15 replicas.** Serverless option for variable workloads. Not free tier!
