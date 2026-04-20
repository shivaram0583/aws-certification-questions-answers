# Amazon RDS (Relational Database Service)

## What it is
Amazon RDS is a managed relational database service that simplifies setting up, operating, and scaling relational databases in the cloud. It handles routine database tasks such as provisioning, patching, backup, recovery, and scaling, so you can focus on your application.

## Category
Database

## Core use case
When a company needs a relational database (SQL) without the overhead of managing the underlying infrastructure — web applications, e-commerce platforms, ERP/CRM systems, or any workload that requires structured data with relationships and transactions.

## Key features
- Supports 6 database engines: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Amazon Aurora
- **Multi-AZ deployment** for high availability (automatic failover)
- **Read replicas** for read-heavy workloads (up to 15 for Aurora, 5 for others)
- Automated backups with point-in-time recovery (up to 35 days)
- Manual snapshots (retained until you delete them)
- Automatic software patching
- Encryption at rest (KMS) and in transit (SSL/TLS)
- Monitoring with CloudWatch and Enhanced Monitoring
- Supports vertical scaling (change instance type)
- Storage auto-scaling

## Pricing model
- Pay for instance hours, storage (per GB/month), I/O requests, and data transfer
- Pricing models: On-Demand, Reserved Instances (1 or 3 year)
- Multi-AZ costs roughly 2x single-AZ
- **Free Tier:** 750 hours/month of db.t2.micro or db.t3.micro, 20 GB storage, 20 GB backup (12 months)

## Security/compliance angle
- Runs inside your VPC for network isolation
- Security groups control database network access
- Encryption at rest with KMS (must be enabled at creation)
- AWS manages: OS patching, database engine patching, underlying infrastructure
- Customer manages: database user accounts, permissions, data, firewall rules (security groups)
- IAM authentication supported for MySQL and PostgreSQL
- Audit logging available

## Common exam traps
- **RDS is managed, but NOT serverless** (except Aurora Serverless) — you still choose an instance type
- **OS patching on RDS is AWS's responsibility** — unlike EC2 where you patch the OS
- **Multi-AZ is for availability, NOT performance** — you can't read from the standby
- **Read replicas are for performance, NOT availability** — they don't auto-failover (in standard RDS)
- **You can't SSH into an RDS instance** — it's a managed service
- **RDS is for relational data** — if the question says NoSQL, think DynamoDB

## Compare with
| Service | Difference |
|---------|-----------|
| **Aurora** | AWS-built, MySQL/PostgreSQL compatible, 5x faster, higher availability, more expensive |
| **DynamoDB** | NoSQL, key-value/document, serverless, single-digit ms latency, no SQL joins |
| **Redshift** | Data warehouse for analytics (OLAP), not transactional workloads (OLTP) |
| **ElastiCache** | In-memory caching layer (Redis/Memcached), complements RDS |

## Example scenario
An e-commerce company uses Amazon RDS for MySQL with Multi-AZ deployment for their order management system. During peak sales events, they add read replicas to handle the surge in product catalog queries. Automated backups ensure they can recover to any point in the last 35 days.

## Quick memory hook
**"RDS = Managed SQL databases — Multi-AZ for availability, Read Replicas for performance, AWS patches the OS"**
