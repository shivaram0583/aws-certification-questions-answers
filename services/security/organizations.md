# AWS Organizations

## What it is
AWS Organizations is a free service for managing multiple AWS accounts from a single central location. It lets you group accounts into **Organizational Units (OUs)**, apply policies across accounts, and consolidate billing into one payment method. It is essential for enterprises managing many AWS accounts.

## Category
Security, Identity & Compliance — Account Management

## Core use case
Centrally manage and govern multiple AWS accounts with consolidated billing and permission guardrails.

## Key features
- **Consolidated billing** — single payment method for all member accounts
- **Service Control Policies (SCPs)** — restrict what services/actions member accounts can use
- **Organizational Units (OUs)** — group accounts by function (e.g., Dev, Prod, Security)
- **Volume discounts** — aggregated usage across accounts qualifies for pricing tiers
- **Automated account creation** — create new AWS accounts programmatically via API
- **Tag policies** — enforce consistent tagging across accounts

## Pricing model
- **Free** to use — no additional charge for AWS Organizations itself
- You only pay for the AWS resources used in each member account

## Security/compliance angle
- SCPs act as permission **boundaries** — they restrict what IAM policies can do in member accounts
- SCPs do **NOT grant permissions** — they only limit maximum available permissions
- SCPs affect the **root user** of member accounts
- SCPs do **NOT affect the management (payer) account**
- Use SCPs to enforce compliance (e.g., block certain regions, prevent disabling CloudTrail)

## Common exam traps
- SCPs **restrict**, they do not **grant** permissions — you still need IAM policies to allow actions
- SCPs affect all users in member accounts **including the root user**
- SCPs do **NOT** apply to the **management account** — it always retains full access
- Organizations ≠ Control Tower — Organizations is the foundation, Control Tower adds guardrails on top
- Consolidated billing is a feature of Organizations, not a separate service

## Compare with

| Service | Difference |
|---------|------------|
| AWS Control Tower | Control Tower uses Organizations underneath but adds guardrails, landing zone, and Account Factory |
| IAM Policies | IAM grants/denies permissions within an account; SCPs set the maximum boundary across accounts |
| AWS Config | Config evaluates resource compliance; Organizations manages account structure and policies |

## Example scenario
A company has 20 AWS accounts across development, staging, and production. They use AWS Organizations to group them into OUs, apply an SCP to block all activity outside `us-east-1` and `eu-west-1`, and receive a single consolidated bill with volume discounts on S3 usage.

## Quick memory hook
**Organizations = multi-account boss** — one bill, one structure, SCPs set the rules (but never grant permissions).
