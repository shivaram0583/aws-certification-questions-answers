# AWS CloudTrail

## What it is
AWS CloudTrail is a service that records API calls and account activity across your AWS infrastructure. It provides an audit trail of who did what, when, and from where. Every action taken in the AWS Management Console, CLI, SDK, or by AWS services is logged as an event.

## Category
Monitoring / Security / Governance

## Core use case
When a company needs to audit activity in their AWS account — tracking who created or deleted resources, investigating security incidents, meeting compliance requirements, or troubleshooting operational issues.

## Key features
- Records API calls across all AWS services
- **Event history:** Last 90 days of management events (free, enabled by default)
- **Trails:** Configure delivery of events to an S3 bucket for long-term storage
- **CloudTrail Lake:** Query events using SQL
- Supports management events (control plane) and data events (data plane, e.g., S3 object access)
- Multi-Region and organization-wide trails
- Log file integrity validation (detect tampering)
- Integration with CloudWatch Logs for real-time alerting
- Insights events to detect unusual API activity

## Pricing model
- **Free:** One copy of management events per Region (90-day history)
- Trails to S3: charges for S3 storage and optional CloudWatch Logs delivery
- Data events: charged per 100,000 events
- CloudTrail Lake: charged per query and per data ingested
- Insights events: charged per event analyzed

## Security/compliance angle
- **Essential for compliance** — SOC, PCI DSS, HIPAA all require audit logging
- Records who, what, when, where for every API call
- Log file integrity validation ensures logs haven't been tampered with
- Store logs in S3 with encryption and access controls
- Use S3 Object Lock to prevent deletion of audit logs
- Customer must enable trails for long-term storage (beyond 90 days)
- Combine with CloudWatch alarms for real-time security alerting

## Common exam traps
- **CloudTrail ≠ CloudWatch** — Trail = audit log of API calls; Watch = performance metrics and alarms
- **CloudTrail is enabled by default** — but only keeps 90 days of management events; for long-term, create a trail
- **CloudTrail records WHO did something** — CloudWatch records HOW the system is performing
- **Data events are not recorded by default** — you must explicitly enable them (e.g., S3 object-level operations)
- "Who terminated an EC2 instance?" → **CloudTrail**
- "CPU usage of an EC2 instance?" → **CloudWatch**

## Compare with
| Service | Difference |
|---------|-----------|
| **CloudWatch** | Performance monitoring (metrics, logs, alarms), not API audit trail |
| **AWS Config** | Records resource configuration changes and evaluates compliance rules |
| **VPC Flow Logs** | Records network traffic (IP-level), not API calls |
| **GuardDuty** | Threat detection using CloudTrail logs + other sources, not the log itself |

## Example scenario
A security team investigates an incident where an S3 bucket was made public. They use CloudTrail to find the exact API call (PutBucketPolicy), the IAM user who made the change, the source IP address, and the timestamp. They then set up a CloudWatch alarm on this CloudTrail event to alert them if it happens again.

## Quick memory hook
**"CloudTrail = Trail of API calls — WHO did WHAT, WHEN — your audit log"**
