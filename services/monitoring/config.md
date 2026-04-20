# AWS Config

## What it is
AWS Config is a service that tracks and records the configuration of your AWS resources over time. It continuously monitors and evaluates resource configurations against desired settings, helping you assess compliance and troubleshoot changes. Think of it as a "configuration history recorder" for your AWS account.

## Category
Monitoring & Governance

## Core use case
Auditing and evaluating the compliance of AWS resource configurations over time.

## Key features
- **Configuration recording** — continuously tracks resource configuration changes
- **Compliance rules** — evaluate resources against predefined or custom rules (e.g., "all S3 buckets must have encryption enabled")
- **Configuration history** — view how a resource was configured at any point in time
- **Configuration snapshots** — point-in-time capture of all resource configurations
- **Remediation actions** — automatically fix non-compliant resources using SSM Automation
- **Aggregator** — collect Config data across multiple accounts and regions
- **Conformance packs** — group of Config rules and remediation actions as a single entity

## Pricing model
- Pay per configuration item recorded
- Pay per Config rule evaluation
- Pay per conformance pack evaluation
- No free tier for Config

## Security/compliance angle
- Ensures resources comply with internal policies and regulatory standards
- Provides evidence for audits (configuration history)
- Can enforce security baselines (e.g., "all EBS volumes must be encrypted")
- Part of the AWS compliance toolkit alongside CloudTrail and Security Hub

## Common exam traps
- **Config ≠ CloudWatch** — Config tracks *configuration changes*, NOT real-time performance metrics
- **Config ≠ CloudTrail** — Config records *what the resource looks like*, CloudTrail records *who made API calls*
- **Config does NOT prevent changes** — it detects and evaluates, but does not block actions
- Config rules evaluate compliance, they don't enforce it (remediation is optional)

## Compare with

| Service | Difference |
|---------|-----------|
| CloudWatch | CloudWatch monitors *performance metrics* (CPU, memory); Config monitors *resource configuration* |
| CloudTrail | CloudTrail logs *API activity* (who did what); Config records *resource state* (what it looks like) |
| Security Hub | Security Hub aggregates findings from multiple services including Config; Config focuses on configuration compliance |
| Systems Manager | Systems Manager *manages* resources; Config *audits* resource configurations |

## Example scenario
Your company policy requires all S3 buckets to have versioning enabled. AWS Config continuously evaluates all S3 buckets against this rule. When someone creates a bucket without versioning, Config flags it as **non-compliant** and can trigger an auto-remediation to enable versioning.

## Quick memory hook
**"Config = Configuration Cop"** — it watches your resource configs and tells you when they break the rules. Think: *configuration compliance over time*.
