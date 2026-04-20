# Amazon Inspector

## What it is
Amazon Inspector is an **automated vulnerability management** service that continuously scans your AWS workloads for software vulnerabilities (CVEs) and unintended network exposure. It supports EC2 instances, ECR container images, and Lambda functions — with no agents required for container and Lambda scanning.

## Category
Security, Identity & Compliance — Vulnerability Management

## Core use case
Automatically scan EC2 instances, container images, and Lambda functions for known software vulnerabilities and network misconfigurations.

## Key features
- **Continuous scanning** — automatically rescans when new CVEs are published or workloads change
- **Supported workloads:**
  - EC2 instances (OS and software package vulnerabilities)
  - Amazon ECR container images (scans on push and continuously)
  - AWS Lambda functions (code and dependency vulnerabilities)
- **CVE detection** — checks against the National Vulnerability Database (NVD)
- **Network reachability assessment** — identifies unintended network exposure on EC2
- **Risk scoring** — contextual severity scores (not just CVSS) based on exploitability and impact
- **Integration with Security Hub** — findings sent to Security Hub for centralized view
- **EventBridge integration** — automate responses to findings
- **Multi-account support** via AWS Organizations

## Pricing model
- **Pay-per-use** — based on number of instances, images, and functions scanned
- **15-day free trial** available
- No upfront costs or long-term commitments

## Security/compliance angle
- Helps meet vulnerability management requirements for PCI DSS, HIPAA, SOC 2
- Findings include remediation guidance
- Continuous scanning ensures new vulnerabilities are caught quickly
- Supports compliance dashboards via Security Hub

## Common exam traps
- Inspector scans for **vulnerabilities (CVEs)**, not active threats (that's GuardDuty)
- Inspector ≠ GuardDuty — Inspector = vulnerability scanner; GuardDuty = threat detector
- Inspector now supports **EC2, ECR, and Lambda** — older version (v1) was EC2-only
- Inspector does **not** scan S3 for sensitive data (that's Macie)
- "Automated vulnerability scanning" or "CVE detection" → think **Inspector**
- Inspector v2 (current) does not require agents for ECR and Lambda scanning

## Compare with

| Service | Difference |
|---------|------------|
| Amazon GuardDuty | GuardDuty detects active threats via log analysis; Inspector finds software vulnerabilities |
| AWS Security Hub | Security Hub aggregates findings from Inspector and others; Inspector does the actual scanning |
| Amazon Macie | Macie discovers sensitive data in S3; Inspector scans workloads for CVEs |
| AWS Config | Config checks resource configuration compliance; Inspector checks for software vulnerabilities |

## Example scenario
A fintech startup uses Inspector to continuously scan their EC2 fleet and ECR container images. When a critical CVE is published affecting the OpenSSL library, Inspector immediately flags all affected instances and containers with remediation steps. An EventBridge rule notifies the security team via SNS.

## Quick memory hook
**Inspector = vulnerability doctor** — continuously checks your EC2, containers, and Lambda for known diseases (CVEs).
