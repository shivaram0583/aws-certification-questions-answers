# Amazon QuickSight

## What it is
Amazon QuickSight is a cloud-powered business intelligence (BI) service for creating interactive dashboards and visualizations. It connects to various AWS data sources and uses machine learning to provide insights. It uses a unique pay-per-session pricing model, making it cost-effective for large organizations.

## Category
Analytics / Business Intelligence

## Core use case
Creating interactive business intelligence dashboards and data visualizations from AWS data sources.

## Key features
- **Interactive dashboards** — drag-and-drop visualization builder
- **Data sources** — connects to S3, RDS, Redshift, Athena, Aurora, DynamoDB, and more
- **SPICE engine** — Super-fast, Parallel, In-memory Calculation Engine for fast queries
- **ML-powered insights** — anomaly detection, forecasting, natural language queries (Q)
- **QuickSight Q** — ask questions in plain English, get visualizations
- **Embedded analytics** — embed dashboards in applications and websites
- **Pay-per-session pricing** — readers pay only when they view dashboards
- **Multi-tenant** — supports isolated namespaces for SaaS applications
- **Mobile access** — native mobile apps for iOS and Android

## Pricing model
- **Authors**: monthly subscription per user
- **Readers**: pay-per-session pricing (max $5/month per reader)
- **SPICE capacity**: included with subscription; additional capacity available
- **No server costs** — fully managed, serverless
- Free trial available

## Security/compliance angle
- Row-level security (RLS) to restrict data access per user
- Integration with IAM, Active Directory, and SAML for authentication
- Data encrypted at rest and in transit
- VPC connectivity for private data sources
- SOC, HIPAA-eligible, FedRAMP compliant

## Common exam traps
- **QuickSight = BI dashboards** — when exam mentions "dashboards" or "visualizations," think QuickSight
- **Pay-per-session pricing** is unique — readers only pay when they actually use it
- **QuickSight ≠ CloudWatch dashboards** — CloudWatch dashboards are for *operational metrics*; QuickSight is for *business analytics*
- **SPICE** is the in-memory engine — makes queries fast without hitting data sources repeatedly
- QuickSight uses **ML for insights** — anomaly detection and forecasting are built in

## Compare with

| Service | Difference |
|---------|-----------|
| CloudWatch Dashboards | CloudWatch shows *operational metrics*; QuickSight shows *business analytics and BI* |
| Amazon Athena | Athena *runs SQL queries on S3*; QuickSight *visualizes data* from Athena and other sources |
| Amazon Redshift | Redshift is a *data warehouse*; QuickSight is a *BI visualization tool* that can connect to Redshift |
| Third-party BI (Tableau) | QuickSight is *AWS-native, pay-per-session*; Tableau is third-party with traditional licensing |

## Example scenario
Your marketing team needs weekly dashboards showing sales by region, product, and campaign. You connect QuickSight to your Redshift data warehouse, create interactive dashboards, and share them with 50 marketing managers. With pay-per-session pricing, the company only pays when managers actually view the dashboards — saving money compared to per-user licensing.

## Quick memory hook
**"QuickSight = AWS Dashboard Factory"** — see your data, get ML insights, pay per view. Think: *"BI dashboards + SPICE engine + pay-per-session."*
