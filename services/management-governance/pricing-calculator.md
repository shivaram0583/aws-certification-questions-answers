# AWS Pricing Calculator

## What it is
The AWS Pricing Calculator is a free web-based tool that helps you estimate the cost of AWS services before you start using them. You can model your solution, configure services, and compare pricing options (On-Demand, Reserved, Savings Plans) to get an estimated monthly bill.

## Category
Management & Governance / Billing

## Core use case
Estimating AWS costs before deployment by modeling your planned architecture and usage.

## Key features
- **Service cost estimates** — model individual AWS services with specific configurations
- **Solution modeling** — build multi-service architectures and see total estimated cost
- **Pricing comparison** — compare On-Demand, Reserved Instances, and Savings Plans
- **Region comparison** — see how costs vary across AWS regions
- **Export and share** — save estimates as links or CSV files for stakeholders
- **Group estimates** — organize services into groups (e.g., by environment or team)
- **No AWS account required** — anyone can use it from the public website
- **Covers 100+ AWS services**

## Pricing model
- **Completely FREE**
- No AWS account needed
- Available at calculator.aws

## Security/compliance angle
- Helps justify cloud budgets to management before migration
- Supports financial planning and governance
- No sensitive data is entered — it's a modeling tool
- Useful for cost-benefit analysis in compliance documentation

## Common exam traps
- **Pricing Calculator ≠ Cost Explorer** — Pricing Calculator estimates *future/planned costs*; Cost Explorer shows *actual historical costs*
- **Pricing Calculator ≠ Budgets** — Budgets monitors *actual spending with alerts*; Pricing Calculator is for *pre-deployment estimates*
- The old "Simple Monthly Calculator" has been **retired** — the current tool is the **AWS Pricing Calculator**
- It's a **planning tool**, not a monitoring tool
- No AWS account is required to use it

## Compare with

| Service | Difference |
|---------|-----------|
| Cost Explorer | Cost Explorer analyzes *actual past spending*; Pricing Calculator *estimates future costs before use* |
| AWS Budgets | Budgets *monitors and alerts on actual spending*; Pricing Calculator *models planned costs* |
| TCO Calculator | TCO Calculator compared *on-premises vs cloud costs* (now retired); Pricing Calculator *estimates AWS service costs* |

## Example scenario
Your company is considering migrating to AWS. Before committing, you use the AWS Pricing Calculator to model your planned architecture: 5 EC2 instances, an RDS database, S3 storage, and a load balancer. You compare On-Demand vs Reserved Instance pricing and present the estimate to management for budget approval.

## Quick memory hook
**"Pricing Calculator = AWS Price Tag Preview"** — check the price before you buy. Think: *"How much will this cost me BEFORE I use it?"*
