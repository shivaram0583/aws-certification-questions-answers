# Last-Minute Revision — CLF-C02

> Review this sheet in the final 1–2 hours before your exam.

---

## Core Concepts — Quick Recall

### Cloud Benefits (6 Advantages)
1. Trade CapEx for OpEx
2. Benefit from massive economies of scale
3. Stop guessing capacity
4. Increase speed and agility
5. Stop spending money running data centers
6. Go global in minutes

### Well-Architected Framework (6 Pillars)
1. **Operational Excellence** — run and monitor systems
2. **Security** — protect data and systems
3. **Reliability** — recover from failures
4. **Performance Efficiency** — use resources efficiently
5. **Cost Optimization** — avoid unnecessary costs
6. **Sustainability** — minimize environmental impact

### Cloud Adoption Framework (6 Perspectives)
- **Business** — business outcomes
- **People** — culture, org structure, skills
- **Governance** — risk, compliance, budget
- **Platform** — infrastructure, architecture
- **Security** — identity, access, data protection
- **Operations** — manage day-to-day operations

### Migration Strategies (7 Rs)
Rehost → Replatform → Refactor → Repurchase → Retain → Retire → Relocate

---

## Top Services — One-Line Refresher

| Service | One-liner |
|---------|-----------|
| EC2 | Virtual servers in the cloud |
| Lambda | Run code without servers, pay per invocation |
| S3 | Object storage, 11 9s durability |
| EBS | Block storage attached to EC2 |
| EFS | Shared file storage (NFS) across EC2 |
| RDS | Managed relational databases (MySQL, PostgreSQL, etc.) |
| DynamoDB | Serverless NoSQL, single-digit ms latency |
| Aurora | High-performance MySQL/PostgreSQL compatible, 5x faster |
| Redshift | Data warehousing and analytics |
| VPC | Your private network in AWS |
| CloudFront | CDN — cache content at edge locations |
| Route 53 | DNS service |
| ELB | Distribute traffic across targets |
| IAM | Users, roles, policies — who can do what |
| Organizations | Multi-account management + consolidated billing |
| CloudTrail | API call logging (who did what) |
| CloudWatch | Metrics, logs, alarms |
| Config | Resource configuration tracking + compliance |
| KMS | Encryption key management |
| Shield | DDoS protection |
| WAF | Web application firewall (SQL injection, XSS) |
| GuardDuty | Threat detection from logs using ML |
| Inspector | Vulnerability scanning |
| Trusted Advisor | Best practice recommendations (cost, security, etc.) |
| SNS | Push notifications, pub/sub |
| SQS | Message queue, decoupling |
| CloudFormation | Infrastructure as Code (templates) |
| Elastic Beanstalk | Deploy apps without managing infrastructure |
| Fargate | Serverless containers |
| Snow Family | Physical data transfer devices |

---

## Pricing Quick Recall

| Model | Key Point |
|-------|-----------|
| On-Demand | No commitment, highest cost |
| Reserved | 1–3 year commitment, up to 72% off |
| Spot | Up to 90% off, can be interrupted |
| Savings Plans | $/hr commitment, flexible across services |
| Free Tier | 12-month free, always free, trials |

**Data transfer:** Inbound = free. Outbound = charged. Between AZs = charged. Between Regions = charged.

---

## Support Plans Quick Recall

| Plan | Trusted Advisor | TAM | Case Severity Response |
|------|----------------|-----|----------------------|
| Basic | 7 core checks | ❌ | No tech support cases |
| Developer | 7 core checks | ❌ | General: 24 hrs, System impaired: 12 hrs |
| Business | Full | ❌ | Production system impaired: 4 hrs, down: 1 hr |
| Enterprise On-Ramp | Full | Pool | Business-critical: 30 min |
| Enterprise | Full | Designated | Business-critical: 15 min |

---

## Shared Responsibility — Final Check

**AWS manages:** Physical security, hardware, networking, hypervisor, managed service infrastructure

**Customer manages:** Data, IAM, OS patching (EC2), firewall rules, encryption, application code

**Shared:** Patch management, configuration management, awareness & training

---

## Global Infrastructure Numbers

- **30+** Regions worldwide
- **90+** Availability Zones
- **400+** Edge Locations and regional edge caches
- Each Region has **2 or more** AZs
- AZs are physically separated but connected by low-latency links

---

## Final Pattern Recognition

- **"Fully managed"** = AWS handles the heavy lifting
- **"Serverless"** = Lambda, Fargate, DynamoDB, S3, SNS, SQS
- **"Audit API calls"** = CloudTrail
- **"Set billing alarms"** = CloudWatch Billing Alarms or AWS Budgets
- **"Cost analysis over time"** = Cost Explorer
- **"Estimate future costs"** = AWS Pricing Calculator
- **"Compliance documents"** = AWS Artifact
- **"Centralized security view"** = Security Hub
- **"Physical data migration"** = Snow Family
- **"Hybrid storage"** = Storage Gateway
- **"Hybrid network"** = Direct Connect or VPN
- **"Container orchestration"** = ECS or EKS
- **"DNS routing"** = Route 53
- **"CDN / caching"** = CloudFront
- **"Infrastructure as Code"** = CloudFormation
- **"Deploy without managing infra"** = Elastic Beanstalk
- **"Key management"** = KMS
- **"Secrets management"** = Secrets Manager
- **"Multiple accounts"** = AWS Organizations
- **"Governance at scale"** = Control Tower

---

## Remember These Numbers

| Fact | Value |
|------|-------|
| S3 durability | 99.999999999% (11 nines) |
| S3 Standard availability | 99.99% |
| EC2 SLA availability | 99.99% |
| Max regions you should know | 30+ |
| Minimum AZs per region | 2 |
| Free Tier EC2 | 750 hrs/month t2.micro or t3.micro (12 months) |
| Free Tier S3 | 5 GB (12 months) |
| Free Tier Lambda | 1 million requests/month (always free) |
| Free Tier DynamoDB | 25 GB + 25 WCU + 25 RCU (always free) |

---

**You've got this. Trust your preparation, eliminate wrong answers, and finish strong.**
