# AWS Systems Manager

## What it is
AWS Systems Manager (SSM) is a management service that helps you manage your EC2 instances and on-premises servers at scale. It provides a unified interface for operational tasks like patching, running commands, storing configuration data, and connecting to instances — all without needing SSH keys or open inbound ports.

## Category
Management & Governance

## Core use case
Centralized operational management of EC2 instances and hybrid (cloud + on-premises) infrastructure.

## Key features
- **Session Manager** — browser-based shell access to EC2 without SSH keys or open ports
- **Patch Manager** — automate OS and software patching across your fleet
- **Run Command** — execute commands on multiple instances without SSH
- **Parameter Store** — secure, hierarchical storage for configuration data and secrets (free tier available)
- **Inventory** — collect metadata about instances (installed software, OS, etc.)
- **Automation** — automate common maintenance and deployment tasks
- **Maintenance Windows** — schedule tasks during defined windows
- **State Manager** — keep instances in a defined, consistent state
- **Hybrid support** — manage on-premises servers alongside EC2 instances using the SSM Agent

## Pricing model
- Most SSM features are **free** for EC2 instances
- Parameter Store: free for Standard parameters; charges for Advanced parameters
- On-premises instances: charged per managed instance
- Automation: free for common actions; charges for advanced automations beyond free tier

## Security/compliance angle
- **Session Manager eliminates SSH key management** — no need to open port 22
- All Session Manager sessions are logged (to CloudTrail, S3, or CloudWatch)
- Parameter Store can store encrypted secrets using KMS
- IAM policies control access to SSM features
- Patch Manager helps maintain security compliance by keeping systems updated

## Common exam traps
- **Session Manager ≠ SSH** — Session Manager connects via the SSM Agent, no SSH keys or open ports needed
- **Parameter Store ≠ Secrets Manager** — Parameter Store is simpler and has a free tier; Secrets Manager provides automatic rotation of secrets
- **Systems Manager requires SSM Agent** — the agent must be installed on managed instances (pre-installed on many Amazon Linux and Windows AMIs)
- Systems Manager works with **on-premises servers too** (hybrid)

## Compare with

| Service | Difference |
|---------|-----------|
| Secrets Manager | Secrets Manager *auto-rotates secrets* (database passwords); Parameter Store is *simpler, free-tier config/secret storage* |
| CloudFormation | CloudFormation *provisions new resources*; Systems Manager *manages existing resources* |
| Config | Config *audits resource configuration compliance*; Systems Manager *performs operational tasks* on resources |
| OpsWorks | OpsWorks uses *Chef/Puppet*; Systems Manager is *AWS-native operational management* |

## Example scenario
Your security team requires that all EC2 instances have the latest security patches within 48 hours of release. You use **Patch Manager** to define a patching baseline, schedule a **Maintenance Window**, and use **Run Command** to apply patches across hundreds of instances simultaneously — no SSH required.

## Quick memory hook
**"Systems Manager = Remote Control for Your Servers"** — patch, connect, configure, and manage instances without SSH. Think: *"SSM = Secure Server Management."*
