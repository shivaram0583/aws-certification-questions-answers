# AWS Marketplace

## What it is
AWS Marketplace is a curated digital catalog where you can find, buy, and deploy third-party software that runs on AWS. It offers thousands of listings including AMIs, SaaS applications, containers, and data products. Think of it as an "app store" for enterprise cloud software.

## Category
Management & Governance

## Core use case
Discovering, purchasing, and deploying third-party software solutions on AWS with simplified procurement and billing.

## Key features
- **Software categories** — security, networking, storage, ML, DevOps, business apps, and more
- **Delivery methods:**
  - AMIs (Amazon Machine Images)
  - SaaS subscriptions
  - Containers (ECS/EKS)
  - AWS CloudFormation templates
  - Data products
- **Pricing options:**
  - Pay-as-you-go (hourly/monthly)
  - Annual subscriptions
  - BYOL (Bring Your Own License)
  - Free trials
- **One-click deployment** — launch software directly from the listing
- **Consolidated billing** — software charges appear on your AWS bill
- **Private Marketplace** — restrict available products for your organization
- **Seller programs** — vendors can list and sell their software

## Pricing model
- No charge for browsing the Marketplace
- Pricing varies per listing (set by the vendor)
- Software costs are added to your AWS bill
- Some products have free tiers or trials

## Security/compliance angle
- All listings are reviewed by AWS before publishing
- Private Marketplace lets admins restrict approved software for governance
- Many listings include compliance certifications (HIPAA, SOC, etc.)
- IAM controls who can subscribe to products
- Consolidated billing simplifies procurement and auditing

## Common exam traps
- **Marketplace ≠ AWS-built services** — Marketplace is for *third-party* software
- **BYOL option exists** — you can bring existing licenses from vendors
- **Charges appear on AWS bill** — no separate vendor invoicing (for most listings)
- It's a procurement/deployment tool, not a development service
- Private Marketplace is for *governance* — restricting what employees can buy

## Compare with

| Service | Difference |
|---------|-----------|
| AWS Service Catalog | Service Catalog manages *approved internal AWS resource templates*; Marketplace is for *third-party software purchases* |
| AWS Partner Network (APN) | APN is a *partner program*; Marketplace is the *storefront* where partner software is sold |
| Amazon ECR | ECR stores *your container images*; Marketplace offers *third-party container products* |

## Example scenario
Your security team needs a WAF solution beyond AWS WAF. They browse AWS Marketplace, find a third-party firewall appliance, subscribe with pay-as-you-go pricing, and deploy it with one click. The cost appears on the company's AWS bill — no separate purchase order needed.

## Quick memory hook
**"Marketplace = AWS App Store"** — browse, buy, deploy third-party software. Billed through AWS. Think: *"One-stop shop for cloud software."*
