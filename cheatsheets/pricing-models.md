# Pricing Models Cheatsheet

> AWS pricing models, billing concepts, and cost optimization for CLF-C02.

---

## EC2 Pricing Models

| Model | Commitment | Discount | Can Be Interrupted? | Best For |
|-------|-----------|----------|---------------------|----------|
| **On-Demand** | None | 0% | No | Short-term, unpredictable workloads |
| **Reserved Instances** | 1 or 3 years | Up to 72% | No | Steady-state, predictable workloads |
| **Spot Instances** | None | Up to 90% | **Yes** | Fault-tolerant, flexible workloads |
| **Savings Plans** | 1 or 3 years ($/hr) | Up to 72% | No | Flexible commitment across instance types |
| **Dedicated Hosts** | On-Demand or Reserved | Varies | No | Licensing, compliance requirements |
| **Dedicated Instances** | On-Demand pricing | None specific | No | Compliance (hardware isolation) |

### Reserved Instance Payment Options
| Option | Upfront | Monthly | Discount Level |
|--------|---------|---------|---------------|
| All Upfront | Full | $0 | Highest |
| Partial Upfront | Partial | Reduced | Medium |
| No Upfront | $0 | Standard | Lowest |

### Savings Plans Types
| Type | Flexibility | Discount |
|------|------------|----------|
| **Compute Savings Plans** | Any instance family, Region, OS, tenancy | Up to 66% |
| **EC2 Instance Savings Plans** | Specific instance family in a Region | Up to 72% |

---

## General Pricing Principles

### Free Services (Management Only)
- IAM
- VPC (base service)
- AWS Organizations
- Consolidated Billing
- Auto Scaling (the service itself)
- CloudFormation (you pay for provisioned resources)
- Elastic Beanstalk (you pay for provisioned resources)

### Data Transfer Pricing
| Direction | Cost |
|-----------|------|
| Data IN to AWS (from internet) | **Free** |
| Data OUT from AWS (to internet) | **Charged per GB** |
| Data transfer between AZs | Charged |
| Data transfer between Regions | Charged |
| Data transfer within same AZ (private IP) | Free |

### Pay-As-You-Go Principles
- Pay only for what you use
- Pay less when you reserve
- Pay less per unit by using more (volume discounts)
- No long-term contracts required (except Reserved/Savings Plans)

---

## AWS Free Tier

### Always Free (Never Expires)
| Service | Monthly Free Amount |
|---------|-------------------|
| Lambda | 1 million requests + 400,000 GB-seconds |
| DynamoDB | 25 GB storage + 25 WCU + 25 RCU |
| SNS | 1 million publishes |
| SQS | 1 million requests |
| CloudWatch | 10 custom metrics, 10 alarms |
| CloudTrail | 1 management events trail |

### 12-Month Free (From Account Creation)
| Service | Monthly Free Amount |
|---------|-------------------|
| EC2 | 750 hours t2.micro/t3.micro |
| S3 | 5 GB Standard storage |
| RDS | 750 hours db.t2.micro/db.t3.micro |
| CloudFront | 1 TB data transfer out |
| EBS | 30 GB General Purpose (SSD) |
| ELB | 750 hours + 15 GB data |

### Trials (Fixed Duration From First Use)
- Amazon Inspector: 15-day trial
- Amazon GuardDuty: 30-day trial
- Amazon Macie: 30-day trial

---

## Cost Management Tools

| Tool | Purpose | Key Feature |
|------|---------|-------------|
| **AWS Budgets** | Set budgets and alerts | "Notify me when I exceed X" |
| **AWS Cost Explorer** | Visualize and analyze spending | Graphs of past spending + forecasts |
| **AWS Pricing Calculator** | Estimate costs before using | "How much will it cost?" |
| **AWS Cost and Usage Report** | Detailed line-item report | Most granular billing data |
| **Cost Allocation Tags** | Tag resources for cost tracking | Organize costs by project/team/env |
| **AWS Billing Dashboard** | Overview of current charges | Quick look at month-to-date |

---

## Service-Specific Pricing Quick Reference

| Service | Pricing Basis |
|---------|--------------|
| EC2 | Instance hours, data transfer, EBS |
| Lambda | Requests + duration (GB-seconds) |
| S3 | Storage (GB/month) + requests + data transfer out |
| RDS | Instance hours + storage + I/O + data transfer |
| DynamoDB | Read/Write capacity + storage |
| CloudFront | Data transfer out + requests |
| EBS | Provisioned GB/month + I/O (for some types) |
| ELB | Per hour + per LCU (Load Balancer Capacity Unit) |
| Route 53 | Per hosted zone + per query |
| VPC NAT Gateway | Per hour + per GB processed |

---

## Cost Optimization Strategies

1. **Right-sizing** — match instance type to workload needs
2. **Reserved Instances / Savings Plans** — for predictable workloads
3. **Spot Instances** — for fault-tolerant batch processing
4. **Auto Scaling** — scale down when demand is low
5. **S3 Lifecycle Policies** — move data to cheaper storage classes
6. **Turn off unused resources** — dev/test environments during off-hours
7. **Consolidated billing** — volume discounts across accounts
8. **Use managed/serverless services** — pay per use, no idle costs
9. **Monitor with Cost Explorer + Budgets** — catch spending anomalies early
10. **Use Trusted Advisor** — identifies cost optimization opportunities
