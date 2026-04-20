# AWS Trusted Advisor

## What it is
AWS Trusted Advisor is an online tool that provides real-time best practice recommendations to help you optimize your AWS environment. It inspects your AWS account across five categories and suggests improvements. Think of it as your personal AWS consultant built into the console.

## Category
Monitoring & Governance

## Core use case
Getting automated best practice recommendations to optimize cost, performance, security, fault tolerance, and service limits.

## Key features
- **Five categories of checks:**
  - **Cost Optimization** — identify idle or underutilized resources
  - **Performance** — improve speed and responsiveness
  - **Security** — close security gaps (e.g., open security groups, MFA on root)
  - **Fault Tolerance** — increase availability and redundancy
  - **Service Limits** — warn when approaching AWS service quotas
- **Basic/Developer Support** — 7 core checks only (mostly security)
- **Business/Enterprise Support** — full set of checks (50+)
- **API access** — programmatic access with Business+ support
- **Weekly email notifications** — (Business+ support plans)
- **CloudWatch integration** — monitor check status with alarms

## Pricing model
- 7 core checks available to ALL AWS accounts (free)
- Full checks require **Business or Enterprise Support plan**
- No separate charge for Trusted Advisor itself — tied to support plan

## Security/compliance angle
- Core security checks include: S3 bucket permissions, security groups (unrestricted access), IAM use, MFA on root account, EBS/RDS public snapshots
- Helps identify security vulnerabilities before they become incidents
- Part of AWS security best practices

## Common exam traps
- **7 core checks are free for everyone** — but full checks need Business+ support
- **Trusted Advisor ≠ Config** — Trusted Advisor gives *recommendations*; Config tracks *compliance of configurations*
- **Trusted Advisor ≠ Inspector** — Inspector scans EC2/containers for *software vulnerabilities*; Trusted Advisor checks *account-level best practices*
- The exam loves to ask which checks are available on Basic vs Business support plans

## Compare with

| Service | Difference |
|---------|-----------|
| AWS Config | Config evaluates *resource configuration compliance*; Trusted Advisor gives *broad best practice recommendations* |
| AWS Inspector | Inspector finds *software vulnerabilities* in EC2/containers; Trusted Advisor checks *account-level best practices* |
| Security Hub | Security Hub *aggregates security findings*; Trusted Advisor *recommends improvements* across 5 categories |
| Cost Explorer | Cost Explorer *analyzes past spending*; Trusted Advisor *recommends cost savings* |

## Example scenario
You open Trusted Advisor and see a warning under **Cost Optimization**: you have 3 EC2 instances with less than 10% CPU utilization over the past 14 days. It recommends downsizing or terminating them to save money. Under **Security**, it flags that your root account does not have MFA enabled.

## Quick memory hook
**"Trusted Advisor = Your AWS Best Friend giving advice"** — 5 categories, 7 free core checks, full checks need Business+ support. Think: *"Trust me, you should fix this."*
