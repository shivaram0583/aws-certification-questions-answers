# Must-Remember Facts — Flashcards

> Critical facts, numbers, and concepts that appear frequently on CLF-C02.

---

## Numbers You MUST Know

| Fact | Value |
|------|-------|
| S3 durability | 99.999999999% (11 nines) |
| S3 Standard availability | 99.99% |
| Minimum AZs per Region | 2 |
| AWS Regions | 30+ |
| Edge Locations | 400+ |
| Lambda max execution time | 15 minutes |
| Lambda free tier | 1 million requests/month (always free) |
| S3 free tier | 5 GB (12 months) |
| EC2 free tier | 750 hours/month t2/t3.micro (12 months) |
| RDS free tier | 750 hours/month db.t2/t3.micro (12 months) |
| DynamoDB free tier | 25 GB + 25 RCU + 25 WCU (always free) |
| Reserved Instance discount | Up to 72% |
| Spot Instance discount | Up to 90% |
| S3 max object size | 5 TB |
| EBS max volume size | 64 TB |
| CloudTrail free event history | 90 days |
| SQS message retention | Up to 14 days |
| Well-Architected pillars | 6 |
| CAF perspectives | 6 |
| Migration strategies | 7 Rs |

---

## Facts That Catch People Off Guard

1. **IAM is global** — not Region-specific
2. **S3 bucket names are globally unique** — but data is stored in a Region
3. **EBS volumes cannot be attached cross-AZ** — instance and volume must be in the same AZ
4. **Spot Instances CAN be interrupted** — never use for critical databases
5. **Root account can't be restricted by IAM policies** — only by SCPs in Organizations
6. **SCPs don't grant permissions** — they only set maximum boundaries
7. **Data transfer IN to AWS is free** — outbound is charged
8. **Multi-AZ (RDS) is for availability** — you can't read from the standby
9. **Read Replicas are for performance** — they don't auto-failover (except Aurora)
10. **CloudFormation and Elastic Beanstalk are free** — you pay for the resources they create
11. **Lambda@Edge runs at CloudFront edge locations** — not in a Region
12. **Route 53 is named after port 53** — the DNS port number
13. **Aurora stores 6 copies of data across 3 AZs** — automatically
14. **Security Groups have no deny rules** — only allow rules
15. **NACLs evaluate rules by number** — lowest number wins

---

## Service → Category Quick Map

| When You See... | Think... |
|----------------|----------|
| "Serverless compute" | Lambda |
| "Serverless containers" | Fargate |
| "Serverless NoSQL" | DynamoDB |
| "Serverless queries on S3" | Athena |
| "Infrastructure as Code" | CloudFormation |
| "Platform as a Service" | Elastic Beanstalk |
| "DNS" | Route 53 |
| "CDN" | CloudFront |
| "DDoS protection" | Shield |
| "SQL injection protection" | WAF |
| "Threat detection" | GuardDuty |
| "Vulnerability scanning" | Inspector |
| "Sensitive data in S3" | Macie |
| "Compliance reports" | Artifact |
| "API call audit" | CloudTrail |
| "Performance metrics" | CloudWatch |
| "Configuration compliance" | Config |
| "Central security view" | Security Hub |
| "Encryption keys" | KMS |
| "Secrets/passwords" | Secrets Manager |
| "SSL/TLS certificates" | Certificate Manager |
| "Physical data migration" | Snow Family |
| "Hybrid storage" | Storage Gateway |
| "Hybrid network (dedicated)" | Direct Connect |
| "Hybrid network (encrypted, quick)" | VPN |
| "Multiple accounts" | Organizations |
| "Multi-account governance" | Control Tower |
| "Cost alerts" | Budgets |
| "Cost analysis" | Cost Explorer |
| "Cost estimation" | Pricing Calculator |
| "Managed Kubernetes" | EKS |
| "AWS container orchestration" | ECS |
| "Data warehouse" | Redshift |
| "Real-time streaming" | Kinesis |
| "ETL" | Glue |
| "BI dashboards" | QuickSight |
| "Pub/sub messaging" | SNS |
| "Message queue" | SQS |
| "Event routing" | EventBridge |
| "Email sending" | SES |

---

## Shared Responsibility Quick Facts

- **Customer ALWAYS responsible for:** data, IAM, encryption decisions
- **AWS ALWAYS responsible for:** physical security, hardware, networking, hypervisor
- **EC2 OS patching:** Customer
- **RDS OS patching:** AWS
- **Lambda runtime patching:** AWS
- **S3 bucket policies:** Customer
- **S3 infrastructure:** AWS

---

## Support Plan Key Facts

- **Basic:** Free, no tech support, 7 Trusted Advisor checks
- **Developer:** $29+/mo, email support, business hours
- **Business:** $100+/mo, 24/7 phone, full Trusted Advisor, 1-hour response (production down)
- **Enterprise On-Ramp:** $5,500+/mo, pool of TAMs, 30-minute response
- **Enterprise:** $15,000+/mo, designated TAM, 15-minute response

---

## Free Services (The Service Itself)

These services are free to use — you only pay for the resources they provision:
- IAM
- VPC (base)
- Auto Scaling (the service)
- CloudFormation
- Elastic Beanstalk
- Organizations
- Cost Explorer
- AWS Billing Dashboard

---

## AWS Account Best Practices

1. Enable MFA on root account
2. Don't use root for daily tasks
3. Create individual IAM users
4. Use groups to assign permissions
5. Apply least privilege
6. Enable CloudTrail
7. Use AWS Organizations for multiple accounts
8. Enable billing alerts
