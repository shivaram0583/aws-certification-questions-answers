# AWS Security Hub

## What it is
AWS Security Hub is a **central security dashboard** that aggregates, organizes, and prioritizes security findings from multiple AWS services and third-party tools. It provides automated compliance checks against industry standards and gives you a comprehensive view of your security posture across all your AWS accounts.

## Category
Security, Identity & Compliance — Security Posture Management

## Core use case
Centralize and prioritize security findings from GuardDuty, Inspector, Macie, Config, and other services in a single dashboard.

## Key features
- **Aggregates findings from:**
  - Amazon GuardDuty (threat detection)
  - Amazon Inspector (vulnerability scanning)
  - Amazon Macie (sensitive data discovery)
  - AWS Config (resource compliance)
  - AWS Firewall Manager
  - IAM Access Analyzer
  - Third-party partner tools
- **Automated compliance checks** against:
  - AWS Foundational Security Best Practices
  - CIS AWS Foundations Benchmark
  - PCI DSS
- **Security score** — overall score based on passed/failed checks
- **Priority-based findings** — severity levels help you focus on what matters most
- **Cross-account and cross-region aggregation** via Organizations
- **EventBridge integration** — automate responses to findings
- **AWS Security Finding Format (ASFF)** — standardized format for all findings

## Pricing model
- **Pay-per-use** — based on number of compliance checks and findings ingested
- **30-day free trial** available
- No upfront costs

## Security/compliance angle
- Provides continuous compliance monitoring against industry standards
- Centralizes security findings to reduce alert fatigue
- Enables automated remediation via EventBridge + Lambda
- Supports multi-account governance through Organizations

## Common exam traps
- Security Hub **aggregates** findings — it does NOT do the scanning itself
- Security Hub ≠ GuardDuty — GuardDuty detects threats; Security Hub collects and displays findings from GuardDuty and others
- Security Hub requires **AWS Config** to be enabled for compliance checks to work
- "Central dashboard for security findings" → think **Security Hub**
- Security Hub is not a replacement for individual services — it sits on top as an aggregator

## Compare with

| Service | Difference |
|---------|------------|
| Amazon GuardDuty | GuardDuty detects threats; Security Hub aggregates findings from GuardDuty and other services |
| Amazon Inspector | Inspector scans for vulnerabilities; Security Hub collects Inspector's findings in one place |
| AWS Config | Config evaluates resource compliance; Security Hub uses Config for compliance checks and aggregates results |
| Amazon Macie | Macie finds sensitive data in S3; Security Hub collects Macie's findings |
| AWS CloudWatch | CloudWatch monitors performance metrics; Security Hub monitors security findings |

## Example scenario
A security team enables Security Hub across 50 accounts in their Organization. It pulls in findings from GuardDuty (compromised instances), Inspector (unpatched CVEs), and Macie (exposed PII in S3). The team uses the security score dashboard to prioritize critical findings and sets up EventBridge rules to auto-remediate common issues.

## Quick memory hook
**Security Hub = security command center** — all findings from all services on one screen, with a compliance score card.
