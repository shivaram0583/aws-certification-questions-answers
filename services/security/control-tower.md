# AWS Control Tower

## What it is
AWS Control Tower provides the easiest way to **set up and govern a secure, multi-account AWS environment** (called a landing zone). It builds on top of AWS Organizations and automates account setup with best-practice blueprints, pre-configured guardrails, and an Account Factory for creating new accounts with standardized configurations.

## Category
Security, Identity & Compliance — Multi-Account Governance

## Core use case
Quickly set up a well-architected multi-account environment with automated governance and compliance guardrails.

## Key features
- **Landing zone** — pre-configured, best-practice multi-account environment
- **Guardrails** — high-level governance rules:
  - **Preventive guardrails** — stop actions that violate policies (implemented via SCPs)
  - **Detective guardrails** — detect non-compliant resources (implemented via AWS Config rules)
- **Account Factory** — self-service tool to create new pre-configured AWS accounts
- **Dashboard** — centralized view of accounts, guardrails, and compliance status
- **Built on top of AWS Organizations** — uses OUs and SCPs underneath
- **Integrates with:** AWS SSO (IAM Identity Center), CloudTrail, Config, Organizations
- **Customizable blueprints** — define account baselines for networking, logging, security

## Pricing model
- **No additional charge** for Control Tower itself
- You pay for the underlying AWS services it provisions (Config, CloudTrail, S3, SNS, etc.)
- AWS Organizations is free

## Security/compliance angle
- Mandatory guardrails enforce essential security controls (e.g., disallow public S3 buckets)
- Centralized logging — CloudTrail and Config logs in a dedicated log archive account
- Audit account for cross-account security auditing
- Preventive guardrails use SCPs to enforce rules before violations happen
- Detective guardrails use Config rules to flag violations after they occur

## Common exam traps
- Control Tower **uses Organizations underneath** — it is NOT a replacement for Organizations
- Control Tower ≠ Organizations — Control Tower adds guardrails, Landing Zone, and Account Factory on top
- Guardrails are **not the same as SCPs** — preventive guardrails use SCPs, detective guardrails use Config
- "Set up a multi-account environment with governance" → think **Control Tower**
- "Manage multiple accounts with consolidated billing" → think **Organizations**
- Control Tower provisions a **log archive account** and **audit account** automatically

## Compare with

| Service | Difference |
|---------|------------|
| AWS Organizations | Organizations manages accounts and SCPs; Control Tower adds landing zone, guardrails, and Account Factory on top |
| AWS Config | Config evaluates resource compliance; Control Tower uses Config for detective guardrails |
| AWS CloudFormation | CloudFormation provisions resources with templates; Control Tower uses it internally for account setup |
| AWS Service Catalog | Service Catalog provides approved product portfolios; Control Tower's Account Factory uses it to provision accounts |

## Example scenario
A growing startup wants to expand from 1 AWS account to a proper multi-account setup. They use Control Tower to create a landing zone with a security OU and production OU. They enable preventive guardrails to block public S3 buckets and detective guardrails to flag unencrypted EBS volumes. Team leads use Account Factory to spin up new project accounts with standardized configurations.

## Quick memory hook
**Control Tower = autopilot for multi-account setup** — landing zone (runway), guardrails (safety rails), Account Factory (assembly line).
