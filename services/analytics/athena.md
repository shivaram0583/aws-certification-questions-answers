# Amazon Athena

## What it is
Amazon Athena is a serverless, interactive query service that lets you analyze data directly in Amazon S3 using standard SQL. There is no infrastructure to set up or manage — just point Athena at your S3 data, define a schema, and start querying. It is built on the open-source Presto engine.

## Category
Analytics

## Core use case
Running ad-hoc SQL queries on data stored in Amazon S3 without setting up any servers or databases.

## Key features
- **Serverless** — no infrastructure to provision, manage, or scale
- **Standard SQL** — use familiar SQL syntax to query data
- **Query S3 directly** — no need to load data into a separate database
- **Supports multiple formats** — CSV, JSON, Parquet, ORC, Avro, and more
- **Integration with AWS Glue Data Catalog** — use Glue as a metadata store for schemas
- **Federated queries** — query data across S3, on-premises, and other cloud sources
- **Saved queries and workgroups** — organize queries and control access/costs per team
- **Compressed data support** — query compressed files to reduce costs

## Pricing model
- **Pay per query** — $5 per TB of data scanned
- No charges when queries are not running
- Use columnar formats (Parquet, ORC) to reduce data scanned and save money
- No upfront costs or commitments

## Security/compliance angle
- Integrates with IAM for access control
- Supports encryption of query results (SSE-S3, SSE-KMS)
- VPC endpoints for private connectivity
- Query history and results are logged
- Workgroups can enforce data scan limits per team

## Common exam traps
- **Athena is SERVERLESS** — no servers to manage, no clusters to configure
- **Athena queries S3** — the data must be in S3 (not EBS, not RDS)
- **Pay per TB scanned** — use Parquet/ORC to reduce costs (less data scanned)
- **Athena ≠ Redshift** — Athena is for *ad-hoc queries on S3*; Redshift is a *managed data warehouse*
- **Athena + Glue** — Glue Data Catalog is commonly used to define schemas for Athena

## Compare with

| Service | Difference |
|---------|-----------|
| Amazon Redshift | Redshift is a *provisioned data warehouse* for complex analytics; Athena is *serverless ad-hoc queries on S3* |
| AWS Glue | Glue is an *ETL service*; Athena is a *query service*. Glue Data Catalog provides schemas for Athena |
| Amazon EMR | EMR runs *Hadoop/Spark clusters* for big data processing; Athena is *serverless SQL queries* |
| Amazon RDS | RDS is a *managed relational database*; Athena *queries flat files in S3* |

## Example scenario
Your company stores application access logs in S3 as CSV files. A security analyst needs to quickly find all failed login attempts from last week. Instead of loading data into a database, they use Athena to write a SQL query directly against the S3 logs and get results in seconds — no infrastructure needed.

## Quick memory hook
**"Athena = SQL for S3"** — serverless, pay per query, no servers. Think: *"Point at S3, write SQL, get answers."*
