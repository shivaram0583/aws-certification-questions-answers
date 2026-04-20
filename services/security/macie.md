# Amazon Macie

## What it is
Amazon Macie is a data security service that uses **machine learning (ML) and pattern matching** to automatically discover, classify, and protect **sensitive data** stored in Amazon S3. It is purpose-built to find personally identifiable information (PII), financial data, and other sensitive content across your S3 buckets.

## Category
Security, Identity & Compliance — Data Privacy & Protection

## Core use case
Discover and protect sensitive data (PII, financial data, credentials) in Amazon S3 buckets using automated ML-based scanning.

## Key features
- **Automated sensitive data discovery** in S3:
  - Personally Identifiable Information (PII) — names, addresses, SSNs, passport numbers
  - Financial data — credit card numbers, bank account numbers
  - Credentials — AWS secret keys, private keys
  - Custom data identifiers — define your own patterns (regex)
- **ML-powered classification** — understands data context, not just patterns
- **S3 bucket inventory** — shows all buckets with security posture (public, encrypted, shared)
- **Policy findings** — alerts when S3 bucket settings reduce security:
  - Bucket made public
  - Encryption disabled
  - Bucket policy changed
- **Multi-account support** via AWS Organizations
- **Integration with Security Hub and EventBridge** for centralized alerts and automation
- **One-click enable** — simple setup via console

## Pricing model
- **Pay-per-use** — based on:
  - Number of S3 buckets evaluated (per bucket per month)
  - Volume of data inspected for sensitive data discovery (per GB)
- **30-day free trial** for S3 bucket inventory and evaluation
- Free tier for the first 1 GB of data processed per month

## Security/compliance angle
- Helps meet data privacy regulations: GDPR, CCPA, HIPAA, PCI DSS
- Identifies exposed sensitive data before it becomes a breach
- Automated alerts for S3 security policy changes
- Supports compliance by knowing where sensitive data lives

## Common exam traps
- Macie is **S3-only** — it does not scan EC2, RDS, or other storage services
- Macie finds **sensitive data**; GuardDuty finds **threats**; Inspector finds **vulnerabilities**
- Macie ≠ GuardDuty — Macie scans data content; GuardDuty analyzes activity logs
- "Find PII in S3" or "discover sensitive data" → think **Macie**
- Macie uses **ML**, not just regex — it understands context
- Macie also monitors S3 bucket security posture (public access, encryption)

## Compare with

| Service | Difference |
|---------|------------|
| Amazon GuardDuty | GuardDuty detects threats via log analysis; Macie discovers sensitive data in S3 |
| Amazon Inspector | Inspector scans for software vulnerabilities; Macie scans for sensitive data content |
| AWS Config | Config checks resource configurations; Macie checks data content for sensitivity |
| AWS Security Hub | Security Hub aggregates findings from Macie and others into one dashboard |

## Example scenario
A financial services company enables Macie across all S3 buckets in their Organization. Macie discovers that a development bucket contains unencrypted files with customer credit card numbers and Social Security numbers. It raises a critical finding in Security Hub, and an EventBridge rule triggers a Lambda function to restrict public access to the bucket immediately.

## Quick memory hook
**Macie = S3 data detective** — uses ML to find your secrets (PII, credit cards, passwords) hiding in S3 buckets.
