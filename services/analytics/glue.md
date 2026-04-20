# AWS Glue

## What it is
AWS Glue is a fully managed, serverless Extract, Transform, and Load (ETL) service. It helps you prepare and transform data for analytics by discovering schemas, cleaning data, and moving it between data stores. It also provides the Glue Data Catalog, which serves as a central metadata repository.

## Category
Analytics

## Core use case
Serverless data preparation and transformation (ETL) for analytics, with centralized metadata management.

## Key features
- **Glue Data Catalog** — central metadata repository (databases, tables, schemas)
  - Used by Athena, Redshift Spectrum, and EMR as a schema store
  - Replaces Apache Hive Metastore
- **Crawlers** — automatically discover data schemas from S3, RDS, Redshift, etc.
  - Populates the Data Catalog with table definitions
- **ETL jobs** — serverless data transformation
  - Auto-generates code (Python or Scala)
  - Visual ETL editor (no coding required)
- **Job bookmarks** — track previously processed data to avoid reprocessing
- **Workflows** — orchestrate complex ETL pipelines
- **Data quality** — evaluate and monitor data quality rules
- **Serverless** — no infrastructure to manage, auto-scales

## Pricing model
- Pay per DPU (Data Processing Unit) hour for ETL jobs
- Crawlers: pay per DPU hour
- Data Catalog: free for first 1 million objects; then per object
- No upfront costs

## Security/compliance angle
- Data encrypted at rest and in transit
- IAM and Lake Formation for fine-grained access control
- VPC connectivity for private data sources
- CloudTrail logging for API activity
- Resource policies for cross-account Data Catalog sharing

## Common exam traps
- **Glue = ETL + Data Catalog** — it does two things: transforms data AND stores metadata
- **Glue Data Catalog is used by Athena** — when exam mentions "metadata" or "schema discovery" with S3 + Athena, think Glue
- **Glue ≠ Kinesis** — Glue is *batch ETL*; Kinesis is *real-time streaming*
- **Crawlers discover schemas automatically** — you don't have to manually define table schemas
- Glue is **serverless** — no clusters to manage

## Compare with

| Service | Difference |
|---------|-----------|
| Amazon Athena | Athena *queries data*; Glue *prepares and transforms data* and provides the schema catalog for Athena |
| Amazon EMR | EMR runs *Hadoop/Spark clusters* (you manage); Glue is *serverless ETL* |
| Amazon Kinesis | Kinesis handles *real-time streaming*; Glue handles *batch ETL processing* |
| AWS Data Pipeline | Data Pipeline *orchestrates data movement*; Glue is a *full ETL service with auto-generated code* |

## Example scenario
Your company has raw CSV files in S3 from different sources with inconsistent formatting. You use a Glue Crawler to scan the files and automatically discover their schemas, populating the Data Catalog. Then you create a Glue ETL job to clean, normalize, and convert the data to Parquet format. Athena then uses the Data Catalog to query the transformed data with SQL.

## Quick memory hook
**"Glue = Data Glue Stick"** — sticks your raw data together, cleans it up, and catalogs it. Think: *"Discover → Transform → Catalog. Serverless ETL."*
