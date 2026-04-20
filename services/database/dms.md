# AWS DMS (Database Migration Service)

## What it is
AWS Database Migration Service (DMS) helps you migrate databases to AWS quickly and securely. The source database remains fully operational during the migration, minimizing downtime. DMS supports both one-time migrations and ongoing replication (continuous data replication/CDC). It works with a wide variety of database engines including relational, NoSQL, and data warehouses.

## Category
Database — Migration

## Core use case
Migrating databases from on-premises, EC2, or other cloud providers to AWS managed database services (RDS, Aurora, DynamoDB, Redshift) with minimal downtime.

## Key features
- **Minimal downtime** — source database stays operational during migration
- **Homogeneous migrations** — same engine to same engine (e.g., Oracle → Oracle on RDS, MySQL → MySQL)
- **Heterogeneous migrations** — different engines (e.g., Oracle → Aurora PostgreSQL, SQL Server → MySQL); requires **AWS SCT (Schema Conversion Tool)**
- **Continuous data replication (CDC)** — Change Data Capture keeps target in sync with source after initial migration
- **Wide source/target support:**
  - Sources: Oracle, SQL Server, MySQL, PostgreSQL, MongoDB, SAP, S3, and more
  - Targets: RDS, Aurora, DynamoDB, Redshift, S3, Kinesis, and more
- **AWS Schema Conversion Tool (SCT)** — converts database schema, stored procedures, and code from one engine to another (used only for heterogeneous migrations)
- **Replication instance** — an EC2 instance managed by AWS that performs the migration
- **Pre-migration assessment** — identifies potential issues before starting
- **Serverless option** — DMS Serverless auto-scales capacity

## Pricing model
- Pay for the **replication instance** (compute) per hour
- **Storage** used by the replication instance
- **Data transfer** charges (standard AWS rates)
- **DMS Serverless** — pay per capacity unit hour (auto-scaled)
- **SCT is free** to download and use
- **Free Tier:** DMS free for 6 months — up to 750 hours/month of a single-AZ dms.t2.micro instance + 50 GB storage

## Security/compliance angle
- **Encryption at rest** for the replication instance using KMS
- **Encryption in transit** using SSL/TLS between source, replication instance, and target
- Runs within your **VPC** — network access controlled by security groups
- **IAM policies** control who can create and manage migration tasks
- Supports **VPN** and **Direct Connect** for secure connections to on-premises sources
- **Audit logging** via CloudTrail

## Common exam traps
- **DMS = migration with minimal downtime** — if the question says "migrate database" → DMS
- **Homogeneous** (same engine) does NOT need SCT; **heterogeneous** (different engines) DOES need SCT
- DMS is for **database migration**, NOT application migration (use AWS Migration Hub or Application Migration Service for apps)
- Don't confuse DMS with **DataSync** — DataSync is for file/storage transfer, DMS is specifically for databases
- DMS can do **continuous replication**, not just one-time migration
- **SCT is a separate tool** (downloaded client) — it's used alongside DMS for schema conversion in heterogeneous migrations
- DMS can migrate **to and from S3** — S3 can be a source or target

## Compare with

| Feature | DMS | SCT | DataSync | Migration Hub |
|---|---|---|---|---|
| Purpose | Database migration | Schema conversion | File/storage transfer | Track migrations |
| Scope | Database data + schema | Schema + code conversion | Files, objects, NFS, SMB | Portfolio tracking |
| Downtime | Minimal | N/A (offline tool) | N/A | N/A |
| When to use | Moving DB to AWS | Changing DB engines | Moving files to AWS | Overview of all migrations |
| Cost | Per instance hour | Free | Per GB transferred | Free |
| Used together | Often with SCT | Often with DMS | Independent | Integrates with DMS |

## Example scenario
> A company wants to migrate their on-premises Oracle database to Amazon Aurora PostgreSQL with minimal downtime. → Use **AWS SCT** to convert the Oracle schema to PostgreSQL, then use **AWS DMS** to migrate the data with continuous replication until cutover.

## Quick memory hook
**DMS = "Database Migration Service" = move your database to AWS.** Same engine → DMS alone. Different engine → DMS + SCT. Minimal downtime, continuous replication (CDC). Remember: DMS moves data, SCT converts schemas.
