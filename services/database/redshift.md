# Amazon Redshift

## What it is
Amazon Redshift is a fully managed, petabyte-scale cloud data warehouse service designed for high-performance analytics. It uses columnar storage and massively parallel processing (MPP) to execute complex analytical queries across large datasets extremely fast. Redshift is built for **OLAP** (Online Analytical Processing), not transactional workloads.

## Category
Database — Data Warehouse / Analytics (OLAP)

## Core use case
Running complex analytical queries and business intelligence (BI) reporting across very large datasets — data warehousing, historical data analysis, aggregations, dashboards, and reporting.

## Key features
- **Columnar storage** — stores data by columns instead of rows, optimized for analytical queries
- **Massively Parallel Processing (MPP)** — distributes queries across multiple nodes for speed
- **Petabyte scale** — handles massive datasets (up to petabytes)
- **Redshift Serverless** — run analytics without provisioning or managing clusters; pay for compute used
- **Redshift Spectrum** — query data directly in S3 without loading it into Redshift (extend your warehouse to your data lake)
- **Concurrency Scaling** — automatically adds capacity for burst query demand
- **SQL interface** — uses standard SQL; integrates with BI tools (QuickSight, Tableau, etc.)
- **Machine Learning** — built-in ML capabilities with SQL (AQUA — Advanced Query Accelerator)
- **Automatic backups** — continuous, incremental backups to S3; up to 35-day retention
- **Cross-region snapshots** for disaster recovery

## Pricing model
- **On-demand:** pay per node per hour (no commitment)
- **Reserved Instances:** 1- or 3-year terms for significant savings
- **Redshift Serverless:** pay per RPU (Redshift Processing Unit) per second
- **Redshift Spectrum:** pay per TB of data scanned in S3
- **Storage:** included with provisioned nodes; additional managed storage charged per GB
- **No free tier** — but Redshift Serverless offers a free trial (limited)

## Security/compliance angle
- **Encryption at rest** using AWS KMS or HSM (hardware security modules)
- **Encryption in transit** using SSL/TLS
- **VPC isolation** — runs inside your VPC; access controlled by security groups
- **IAM integration** for authentication and authorization
- **Audit logging** — tracks all SQL queries for compliance
- **Column-level and row-level security** — granular access control
- Supports compliance standards (SOC, PCI DSS, HIPAA, etc.)

## Common exam traps
- Redshift is **OLAP** (analytics), **NOT OLTP** (transactions) — for OLTP use RDS or Aurora
- If the question mentions **data warehouse**, **analytics**, **BI**, or **reporting on large datasets** → Redshift
- Don't confuse with **Athena** — both query data, but Redshift is a provisioned warehouse while Athena is serverless query service for S3
- **Redshift Spectrum** queries S3 data but still requires a Redshift cluster (or Serverless)
- Redshift is **NOT real-time** — it's for batch analytics, not streaming (use Kinesis for streaming)
- Redshift is **relational/SQL** but it's not a transactional database
- Don't confuse with **EMR** — EMR is for big data processing (Hadoop/Spark), Redshift is for SQL analytics

## Compare with

| Feature | Redshift | RDS/Aurora | Athena | DynamoDB |
|---|---|---|---|---|
| Type | Data warehouse (OLAP) | Relational DB (OLTP) | Query service | NoSQL |
| Purpose | Analytics/BI | Transactions | Ad-hoc S3 queries | Key-value/document |
| Storage | Columnar | Row-based | S3 (external) | Key-value |
| Scale | Petabytes | Terabytes | S3 scale | Unlimited |
| Serverless | Redshift Serverless | No (Aurora Serverless for Aurora) | Yes (fully) | Yes (on-demand) |
| SQL | Yes | Yes | Yes | No (PartiQL) |
| Best for | Large-scale reporting | App backends | Ad-hoc queries on S3 | Real-time apps |

## Example scenario
> A company needs to analyze 5 years of sales data (several terabytes) and generate weekly business intelligence reports for leadership. → **Amazon Redshift** — petabyte-scale data warehouse optimized for complex analytical queries and BI reporting.

## Quick memory hook
**Redshift = "Data Warehouse for Analytics."** OLAP, not OLTP. Columnar storage, SQL-based, petabyte scale. Spectrum = query S3 from Redshift. If the question says "analytics" or "warehouse" → Redshift.
