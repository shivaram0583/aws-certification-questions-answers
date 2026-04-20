# AWS Budgets

## What it is
AWS Budgets lets you set custom cost, usage, and reservation budgets and receive alerts when your actual or forecasted spending exceeds your defined thresholds. It is a proactive cost management tool that helps you stay on top of your AWS spending before bills become a surprise.

## Category
Management & Governance / Billing

## Core use case
Setting spending thresholds and receiving alerts when AWS costs or usage exceed (or are forecasted to exceed) defined budgets.

## Key features
- **Budget types:**
  - **Cost budgets** — track spending in dollars
  - **Usage budgets** — track service usage (e.g., EC2 hours)
  - **Reservation budgets** — track RI/Savings Plans utilization and coverage
  - **Savings Plans budgets** — monitor Savings Plans usage
- **Alerts** — email and/or SNS notifications at custom thresholds (e.g., 50%, 80%, 100%)
- **Forecasting** — alerts based on *forecasted* spending, not just actual
- **Budget actions** — automatically apply IAM policies, SCPs, or stop EC2/RDS instances when budget is exceeded
- **Filters** — filter by service, linked account, tag, region, etc.
- **Monthly, quarterly, or annual** budget periods
- **AWS Budgets Reports** — scheduled email reports of budget status

## Pricing model
- First 2 budgets are **free**
- Additional budgets: $0.02 per day per budget (~$0.60/month)
- Budget actions and alerts: no extra charge

## Security/compliance angle
- Budget actions can automatically restrict spending (apply deny policies)
- Helps enforce financial governance across organizations
- IAM controls who can create/modify budgets
- Integrates with AWS Organizations for multi-account budgets

## Common exam traps
- **Budgets ≠ Cost Explorer** — Budgets sets *thresholds and alerts*; Cost Explorer *analyzes past spending*
- **Budgets can take ACTIONS** — not just alerts — it can automatically *restrict resources*
- Budgets supports **forecasted alerts** — warn you *before* you exceed, not just after
- First 2 budgets are free — exam may ask about free tier
- **Budgets ≠ Billing Alarms** — CloudWatch Billing Alarms are simpler; Budgets is more feature-rich

## Compare with

| Service | Difference |
|---------|-----------|
| Cost Explorer | Cost Explorer *analyzes historical spending*; Budgets *sets thresholds and alerts proactively* |
| CloudWatch Billing Alarms | Billing Alarms are *basic threshold alerts*; Budgets offers *more granular controls, filters, and auto-actions* |
| Cost & Usage Report (CUR) | CUR provides *detailed raw billing data*; Budgets provides *alerts and governance* |
| Trusted Advisor | Trusted Advisor *recommends cost optimizations*; Budgets *monitors spending against targets* |

## Example scenario
Your team has a monthly AWS budget of $5,000. You set up an AWS Budget with alerts at 50% ($2,500), 80% ($4,000), and 100% ($5,000). You also configure a budget action to apply an IAM deny policy on EC2 launches if spending exceeds $5,500, preventing runaway costs.

## Quick memory hook
**"Budgets = Spending Alarm Clock"** — set it, forget it, get woken up before you overspend. Think: *"Alert me AND stop me if I spend too much."*
