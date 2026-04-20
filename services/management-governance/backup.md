# AWS Backup

## What it is
AWS Backup is a fully managed, centralized backup service that automates and manages backups across multiple AWS services. Instead of configuring backups individually for each service, AWS Backup provides a single place to define backup policies, schedules, and retention rules.

## Category
Management & Governance / Storage

## Core use case
Centralized, policy-based backup management across AWS services with cross-region and cross-account support.

## Key features
- **Supported services** — EBS, RDS, DynamoDB, EFS, S3, Aurora, FSx, Storage Gateway, EC2 (AMIs), and more
- **Backup plans** — define schedule, retention, and lifecycle rules
- **Backup policies** — apply backup plans across AWS Organizations
- **Backup vault** — secure storage for backups with encryption
- **Cross-region backup** — copy backups to another region for disaster recovery
- **Cross-account backup** — copy backups to another AWS account for extra protection
- **Point-in-time recovery** — restore to a specific moment
- **Compliance reporting** — audit backup activity and compliance
- **Vault Lock** — WORM (Write Once, Read Many) policy for compliance

## Pricing model
- Pay for backup storage consumed (per GB/month)
- Pay for backup restores (per GB restored)
- Pay for cross-region data transfer
- Pricing varies by the type of resource being backed up
- No upfront commitment

## Security/compliance angle
- Backups are encrypted at rest (using AWS KMS)
- **Vault Lock** enforces immutable backups (cannot be deleted) for regulatory compliance
- Cross-account backup protects against account compromise
- IAM policies control who can create/delete/restore backups
- Supports compliance frameworks (HIPAA, SOC, etc.)

## Common exam traps
- **AWS Backup ≠ S3 versioning** — S3 versioning protects *S3 objects*; AWS Backup provides *centralized backup across many services*
- **AWS Backup ≠ snapshots** — you can take EBS/RDS snapshots manually, but AWS Backup *automates and centralizes* this
- **Cross-region AND cross-account** — know that both are supported for disaster recovery
- Vault Lock makes backups **immutable** — important for compliance questions

## Compare with

| Service | Difference |
|---------|-----------|
| EBS Snapshots | EBS snapshots are *manual, per-volume*; AWS Backup *automates and centralizes* across services |
| RDS Automated Backups | RDS has its own backups; AWS Backup provides *unified management* alongside other services |
| S3 Versioning | S3 versioning tracks *object versions*; AWS Backup provides *scheduled, policy-based backups* |
| S3 Glacier | Glacier is *archival storage*; AWS Backup is a *backup management service* that can use various storage |

## Example scenario
Your company runs workloads across EC2, RDS, and DynamoDB. Instead of managing backups separately for each, you create an AWS Backup plan that takes daily backups with 30-day retention, copies them to another region, and enables Vault Lock for immutable compliance backups — all from one console.

## Quick memory hook
**"AWS Backup = One Backup to Rule Them All"** — centralized, automated, cross-region, cross-account. Think: *"One policy, many services, zero manual work."*
