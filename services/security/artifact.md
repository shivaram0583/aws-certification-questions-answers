# AWS Artifact

## What it is
AWS Artifact is a **self-service portal** for accessing AWS compliance reports, certifications, and agreements on demand. It provides instant access to audit documents like SOC reports, PCI DSS attestations, and ISO certifications. You can also review and accept agreements such as the Business Associate Addendum (BAA) for HIPAA.

## Category
Security, Identity & Compliance — Compliance & Audit

## Core use case
Download AWS compliance reports and manage compliance agreements (like BAA) directly from the AWS console.

## Key features
- **Artifact Reports** — download AWS security and compliance documents:
  - SOC 1, SOC 2, SOC 3 reports
  - PCI DSS Attestation of Compliance
  - ISO 27001, ISO 27017, ISO 27018 certifications
  - HIPAA documentation
  - FedRAMP reports
- **Artifact Agreements** — review and accept agreements:
  - Business Associate Addendum (BAA) for HIPAA
  - Available for individual accounts or entire Organization
- **Self-service** — no need to contact AWS support
- **Always up-to-date** — latest versions of reports are available
- **Accessible from the AWS Management Console**

## Pricing model
- **Completely free** — no charge to access or download reports and agreements
- No setup or subscription fees

## Security/compliance angle
- Essential for audit preparation — provides third-party audit reports of AWS infrastructure
- BAA agreement is required before storing Protected Health Information (PHI) on AWS
- Reports prove that **AWS** meets compliance standards (shared responsibility — AWS side)
- Organization-level agreements apply to all member accounts

## Common exam traps
- Artifact provides **AWS's** compliance reports — not your application's compliance
- Artifact is about **downloading documents**, not scanning or monitoring
- Artifact ≠ Inspector — Artifact gives you compliance paperwork; Inspector scans for vulnerabilities
- Artifact ≠ Config — Config checks if your resources comply with rules; Artifact gives you AWS audit docs
- "Where do I get SOC reports?" or "How to sign BAA?" → think **Artifact**
- Artifact is **free** — no cost to download any report

## Compare with

| Service | Difference |
|---------|------------|
| AWS Config | Config evaluates your resource compliance; Artifact provides AWS's compliance documents |
| Amazon Inspector | Inspector scans workloads for vulnerabilities; Artifact provides compliance paperwork |
| AWS Audit Manager | Audit Manager helps you audit your own workloads; Artifact provides AWS's audit reports |
| AWS Security Hub | Security Hub shows security findings; Artifact provides downloadable compliance reports |

## Example scenario
A healthcare company needs to prove to auditors that AWS meets HIPAA requirements. They go to AWS Artifact, download the SOC 2 Type II report and HIPAA documentation, and accept the BAA agreement for their Organization — all without contacting AWS support.

## Quick memory hook
**Artifact = compliance filing cabinet** — open the drawer (portal), grab the report (SOC, PCI, ISO), sign the agreement (BAA), all free.
