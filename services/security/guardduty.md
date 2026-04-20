# Amazon GuardDuty

## What it is
Amazon GuardDuty is an **intelligent threat detection** service that uses machine learning (ML), anomaly detection, and integrated threat intelligence to identify malicious activity in your AWS environment. It continuously monitors your accounts with **no agents or software to install** — just enable it and it starts working.

## Category
Security, Identity & Compliance — Threat Detection

## Core use case
Automatically detect threats, compromised instances, unauthorized access, and suspicious activity across your AWS accounts.

## Key features
- **Analyzes multiple data sources:**
  - AWS CloudTrail event logs (API activity)
  - VPC Flow Logs (network traffic)
  - DNS query logs
  - S3 data event logs
  - EKS audit logs
- **ML-based detection** — learns normal behavior and flags anomalies
- **Integrated threat intelligence** — uses known malicious IPs and domains
- **No agents needed** — no software to deploy or manage
- **Detects:**
  - Cryptocurrency mining on EC2 instances
  - Compromised EC2 instances communicating with botnets
  - Unauthorized IAM credential usage
  - Unusual API calls or data exfiltration
  - Brute-force attacks (SSH, RDP)
- **Multi-account support** via AWS Organizations
- **Automated responses** via EventBridge integration

## Pricing model
- **Pay-per-use** — based on volume of data analyzed
- Charged per million CloudTrail events and per GB of VPC Flow/DNS log data
- **30-day free trial** available
- No upfront costs or commitments

## Security/compliance angle
- Agentless — does not impact workload performance
- Findings categorized by severity: Low, Medium, High
- Can trigger automated Lambda remediation via EventBridge
- Supports multi-account monitoring through Organizations

## Common exam traps
- GuardDuty is for **threat detection**, not prevention — it alerts you, it doesn't block traffic
- **No agents needed** — this is one of its key differentiators
- GuardDuty ≠ Inspector — GuardDuty detects threats; Inspector scans for vulnerabilities
- GuardDuty ≠ WAF — WAF blocks bad traffic; GuardDuty analyzes logs to find threats
- "Cryptocurrency mining detected" → think **GuardDuty**
- GuardDuty analyzes **existing logs** — it doesn't create new logging

## Compare with

| Service | Difference |
|---------|------------|
| Amazon Inspector | Inspector scans for software vulnerabilities (CVEs); GuardDuty detects active threats |
| AWS WAF | WAF blocks malicious web requests; GuardDuty detects threats by analyzing logs |
| AWS Security Hub | Security Hub aggregates findings from GuardDuty and other services into one dashboard |
| Amazon Macie | Macie finds sensitive data in S3; GuardDuty finds threats across the account |
| AWS CloudTrail | CloudTrail logs API calls; GuardDuty analyzes those logs to detect threats |

## Example scenario
A DevOps team enables GuardDuty across all accounts in their Organization. GuardDuty detects that an EC2 instance is communicating with a known cryptocurrency mining pool and flags a high-severity finding. An EventBridge rule triggers a Lambda function to automatically isolate the instance by modifying its security group.

## Quick memory hook
**GuardDuty = security camera with AI** — watches logs (CloudTrail, VPC Flow, DNS), spots bad guys, no agents needed.
