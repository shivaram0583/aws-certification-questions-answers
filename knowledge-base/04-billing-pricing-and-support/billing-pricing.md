# Domain 4: Billing, Pricing, and Support — Revision Notes

---

## EC2 Pricing Models

| Model | Description | Best For | Discount |
|-------|------------|----------|----------|
| **On-Demand** | Pay per second/hour, no commitment | Short-term, unpredictable workloads | None (baseline) |
| **Reserved Instances (RI)** | 1-year or 3-year commitment | Steady-state, predictable workloads | Up to 72% off On-Demand |
| **Savings Plans** | Commit to $/hour for 1 or 3 years | Flexible across instance types/Regions | Up to 72% off On-Demand |
| **Spot Instances** | Bid on unused EC2 capacity | Fault-tolerant, flexible workloads | Up to 90% off On-Demand |
| **Dedicated Hosts** | Physical server dedicated to you | Licensing, compliance, regulatory | Per-host billing |
| **Dedicated Instances** | Instances on hardware dedicated to you | Compliance (less control than Hosts) | Per-instance premium |

### Reserved Instance Payment Options (most to least savings)
1. **All Upfront** — greatest discount
2. **Partial Upfront** — moderate discount
3. **No Upfront** — smallest discount (but still cheaper than On-Demand)

### Savings Plans Types
- **Compute Savings Plans** — most flexible (EC2, Fargate, Lambda); any Region, family, OS
- **EC2 Instance Savings Plans** — locked to instance family + Region; deeper discount

> **Exam Tip:** Spot = cheapest but can be interrupted. Reserved/Savings Plans = predictable workloads. On-Demand = no commitment. "Bring your own license" = Dedicated Hosts.

---

## AWS Free Tier

| Category | Duration | Examples |
|----------|----------|---------|
| **Always Free** | Never expires | Lambda (1M requests/month), DynamoDB (25 GB), SNS, SQS, CloudWatch |
| **12 Months Free** | First 12 months after signup | EC2 (750 hrs/month t2.micro), S3 (5 GB), RDS (750 hrs/month), ELB |
| **Trials** | Short-term from activation | SageMaker, Inspector, GuardDuty, Redshift |

> **Exam Tip:** Free Tier is per account, not per user. T2.micro (or t3.micro where t2 unavailable) for EC2 Free Tier.

---

## Cost Management Tools

| Tool | Purpose | Key Points |
|------|---------|------------|
| **AWS Budgets** | Set custom cost & usage budgets | Alerts via email/SNS when threshold exceeded; can auto-apply actions |
| **AWS Cost Explorer** | Visualize & analyze costs | 12 months history; forecast up to 12 months; filter by service, tag, Region |
| **AWS Pricing Calculator** | Estimate costs before deploying | Public web tool; build cost estimates for solutions |
| **Cost & Usage Report (CUR)** | Most detailed cost report | Line-item data; delivered to S3; used for deep analysis |
| **AWS Cost Anomaly Detection** | Detect unusual spending | ML-powered; automated alerts for unexpected cost spikes |

### Quick Differentiators
- **"Set a spending limit/alert"** → AWS Budgets
- **"Analyze past spending / forecast"** → Cost Explorer
- **"Estimate costs before building"** → Pricing Calculator
- **"Most granular billing data"** → CUR (Cost & Usage Report)

---

## AWS Support Plans

| Feature | Basic | Developer | Business | Enterprise On-Ramp | Enterprise |
|---------|-------|-----------|----------|-------------------|------------|
| **Price** | Free | From $29/mo | From $100/mo | From $5,500/mo | From $15,000/mo |
| **Technical Support** | None | Business-hours email | 24/7 phone, email, chat | 24/7 phone, email, chat | 24/7 phone, email, chat |
| **Response Time (Critical)** | — | — | 1 hour | 30 minutes | 15 minutes |
| **Response Time (General)** | — | 12 business hours | 12 hours | 12 hours | 12 hours |
| **TAM** | No | No | No | Pool of TAMs | Designated TAM |
| **Concierge** | No | No | No | No | Yes |
| **Infrastructure Event Mgmt** | No | No | Extra fee | 1/year included | Included |
| **Trusted Advisor** | 7 core checks | 7 core checks | **Full checks** | **Full checks** | **Full checks** |
| **AWS re:Post** | Community | Community + Private | Community + Private | Community + Private | Community + Private |
| **Training** | No | No | No | No | Online self-paced labs |

> **Exam Tip:** Only **Business and above** get full Trusted Advisor checks and 24/7 phone support. Only **Enterprise** gets a designated TAM and Concierge.

---

## Trusted Advisor — Checks by Plan

| Category | Basic / Developer (7 core checks) | Business / Enterprise (Full) |
|----------|-----------------------------------|------------------------------|
| **Cost Optimization** | ❌ | ✅ (Idle instances, underused EBS, RI optimization) |
| **Performance** | ❌ | ✅ (Over-provisioned, CloudFront optimization) |
| **Security** | ✅ (S3 permissions, SG unrestricted, MFA on root, IAM use, EBS/RDS public snapshots) | ✅ (All security checks) |
| **Fault Tolerance** | ❌ | ✅ (Multi-AZ, backups, redundancy) |
| **Service Limits** | ✅ | ✅ |

> **Exam Tip:** The 7 core checks available to all plans are mostly security + service limits.

---

## Consolidated Billing with AWS Organizations

- **Single payment method** for all accounts in the organization
- **Volume pricing discounts** — aggregated usage across all accounts
- **Free feature** of AWS Organizations
- Each account's bill is still itemized separately
- Shared Reserved Instance and Savings Plans benefits across the organization

### Example
If Account A uses 3 TB of S3 and Account B uses 7 TB, the organization is billed for 10 TB at volume tier pricing (cheaper per-GB rate).

---

## Cost Allocation Tags

| Tag Type | Description | Example |
|----------|------------|---------|
| **AWS-generated** | Automatically applied by AWS (prefix: `aws:`) | `aws:createdBy` |
| **User-defined** | Created by the customer (prefix: `user:`) | `user:Project`, `user:Environment` |

- Tags must be **activated** in Billing Console before they appear in reports
- Used in Cost Explorer and CUR to filter and group costs
- Tags do NOT work retroactively — only applied to future resources

---

## Data Transfer Pricing Rules

| Transfer Type | Cost |
|--------------|------|
| **Data IN** to AWS (from internet) | **Free** |
| **Data OUT** from AWS (to internet) | **Charged** (tiered pricing, first 1 GB/month free from some services) |
| **Between AZs** (same Region) | Charged (small fee) |
| **Between Regions** | Charged (both directions) |
| **Within same AZ** (using private IP) | Free |
| **S3 to CloudFront** | Free |
| **VPC Peering (same AZ)** | Free |

> **Exam Tip:** Data IN = free. Data OUT = costs money. Use CloudFront to reduce data transfer costs.

---

## Support Resources — TAM, Concierge, re:Post

| Resource | Description | Available In |
|----------|------------|-------------|
| **TAM (Technical Account Manager)** | Proactive guidance, architecture reviews, operational support | Enterprise (designated), Enterprise On-Ramp (pool) |
| **Concierge Support Team** | Billing and account best practices, non-technical assistance | Enterprise only |
| **AWS re:Post** | Community Q&A + private support (replaces old Forums) | All plans; private answers from AWS for Developer+ |
| **AWS IQ** | Connect with AWS-certified third-party experts for project work | All accounts |

---

## AWS Marketplace

- Digital catalog of **third-party software** (AMIs, SaaS, CloudFormation templates, data)
- Billed through your AWS account (consolidated billing applies)
- Supports various pricing models: free, BYOL, hourly, monthly, annual, custom
- Can sell your own software on Marketplace

---

## Right-Sizing & Cost Optimization Strategies

### Right-Sizing
- Match instance types/sizes to actual workload needs
- Use **AWS Compute Optimizer** — recommends optimal EC2, Lambda, EBS based on usage
- Use **Cost Explorer** RI recommendations
- Continuously review — don't set and forget

### Cost Optimization Strategies

| Strategy | Description |
|----------|------------|
| Right-size instances | Use Compute Optimizer, CloudWatch metrics |
| Use Reserved Instances / Savings Plans | For predictable workloads |
| Use Spot Instances | For fault-tolerant, batch, and flexible workloads |
| Use S3 Lifecycle Policies | Move infrequently accessed data to cheaper tiers |
| Delete unused resources | Unattached EBS, idle ELBs, unused Elastic IPs |
| Use serverless | Lambda, Fargate — pay only for what you use |
| Use Auto Scaling | Scale down during low demand |
| Leverage Free Tier | Especially for dev/test environments |
| Use CloudFront | Reduce data transfer costs |
| Consolidated billing | Volume discounts across accounts |

---

## Exam Tips Summary

- **On-Demand** = no commitment, highest cost. **Reserved** = 1–3 year, up to 72% off. **Spot** = up to 90% off, can be interrupted.
- **Savings Plans** are more flexible than Reserved Instances
- **Free Tier:** Lambda 1M requests, DynamoDB 25 GB, EC2 t2.micro 750 hrs — these never expire (Lambda, DynamoDB) or last 12 months (EC2)
- **Budgets** = set alerts. **Cost Explorer** = analyze past costs. **Pricing Calculator** = estimate future costs.
- **Trusted Advisor full checks** require Business plan or above
- **TAM** = Enterprise (designated) or Enterprise On-Ramp (pooled)
- **Concierge** = Enterprise only
- Data IN = free, Data OUT = charged, S3 → CloudFront = free
- **Cost Allocation Tags** must be activated before they track costs
- **AWS Compute Optimizer** recommends optimal instance types based on actual utilization
