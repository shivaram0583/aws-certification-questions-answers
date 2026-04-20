# AWS Cost Explorer

## What it is
AWS Cost Explorer is a tool that lets you visualize, understand, and manage your AWS costs and usage over time. It provides interactive charts, filtering, and forecasting so you can analyze where your money is going and plan ahead. It looks at the past to help you plan the future.

## Category
Management & Governance / Billing

## Core use case
Analyzing historical AWS spending patterns, identifying cost drivers, and forecasting future costs.

## Key features
- **Interactive graphs** — visualize costs and usage over daily, monthly, or custom periods
- **Filters and grouping** — slice data by service, account, region, tag, instance type, etc.
- **Forecasting** — predict future spending (up to 12 months) based on historical data
- **Rightsizing recommendations** — suggests EC2 instance type changes to save money
- **Savings Plans recommendations** — identifies potential savings with Savings Plans
- **Reserved Instance (RI) reports** — utilization and coverage reports for RIs
- **Cost allocation tags** — organize costs by custom tags (e.g., team, project)
- **API access** — programmatically query cost data
- **Historical data** — access up to 12 months of cost history

## Pricing model
- **Free to use** for basic cost visualization
- API access: $0.01 per paginated API request
- Rightsizing recommendations: enabled as part of Cost Explorer (no extra charge)

## Security/compliance angle
- IAM policies control who can access Cost Explorer
- Cost allocation tags help with chargeback and financial accountability
- Supports AWS Organizations for multi-account cost visibility
- Helps demonstrate cost governance to auditors

## Common exam traps
- **Cost Explorer ≠ Budgets** — Cost Explorer *analyzes past spending*; Budgets *sets alerts for future spending*
- **Cost Explorer ≠ Pricing Calculator** — Cost Explorer shows *actual past costs*; Pricing Calculator *estimates future costs before using AWS*
- **Rightsizing recommendations** are a Cost Explorer feature — it can suggest smaller/cheaper EC2 instance types
- Cost Explorer has **forecasting** — the exam may ask which service predicts future costs
- Data is available after you **enable** Cost Explorer (not instant — takes ~24 hours)

## Compare with

| Service | Difference |
|---------|-----------|
| AWS Budgets | Budgets *alerts you proactively*; Cost Explorer *analyzes historical data* |
| AWS Pricing Calculator | Pricing Calculator *estimates costs before use*; Cost Explorer *shows actual past costs* |
| Cost & Usage Report (CUR) | CUR provides *raw, detailed billing data* for download; Cost Explorer provides *visual analysis* |
| Trusted Advisor | Trusted Advisor *recommends cost optimizations*; Cost Explorer *visualizes and analyzes spending* |

## Example scenario
At the end of the month, you open Cost Explorer and see your EC2 costs jumped 40%. You filter by instance type and discover that a developer launched several large instances for testing and forgot to terminate them. You also check the rightsizing recommendations, which suggest downsizing 5 instances from m5.xlarge to m5.large.

## Quick memory hook
**"Cost Explorer = Spending Microscope"** — zoom into past costs, forecast future spending, find savings. Think: *"Where did my money go, and where will it go next?"*
