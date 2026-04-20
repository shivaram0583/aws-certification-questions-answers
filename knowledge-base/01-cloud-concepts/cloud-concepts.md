# Domain 1: Cloud Concepts — Revision Notes

---

## 6 Advantages of Cloud Computing

1. **Trade capital expense for variable expense** — Pay only for what you consume instead of investing in data centers upfront.
2. **Benefit from massive economies of scale** — AWS aggregates usage from thousands of customers, achieving lower pay-as-you-go prices.
3. **Stop guessing capacity** — Eliminate guessing; scale up or down in minutes based on actual demand.
4. **Increase speed and agility** — New IT resources are a click away, reducing development cycle time from weeks to minutes.
5. **Stop spending money running and maintaining data centers** — Focus on business differentiators, not infrastructure plumbing.
6. **Go global in minutes** — Deploy applications in multiple AWS Regions worldwide with low latency.

---

## Cloud Computing Models

| Model | You Manage | AWS Manages | AWS Examples |
|-------|-----------|-------------|--------------|
| **IaaS** (Infrastructure as a Service) | OS, runtime, apps, data | Hardware, networking, virtualization | EC2, VPC, EBS |
| **PaaS** (Platform as a Service) | Apps, data | OS, runtime, middleware, hardware | Elastic Beanstalk, RDS, Lambda |
| **SaaS** (Software as a Service) | Just use it | Everything | Amazon WorkSpaces, AWS Managed Grafana, Amazon Chime |

> **Exam Tip:** The higher up the stack (IaaS → PaaS → SaaS), the less you manage.

---

## Cloud Deployment Models

| Model | Description | Example |
|-------|------------|---------|
| **Public Cloud** | Resources owned & operated by a third-party provider, delivered over the internet | AWS, Azure, GCP |
| **Private Cloud (On-Premises)** | Cloud infrastructure operated solely for a single organization | VMware, OpenStack, AWS Outposts |
| **Hybrid Cloud** | Combines public and private clouds, allowing data & apps to be shared between them | On-prem + AWS via VPN/Direct Connect |

---

## Well-Architected Framework — 6 Pillars

### 1. Operational Excellence
- Perform operations as code (IaC)
- Make frequent, small, reversible changes
- Refine operations procedures frequently
- Anticipate failure and learn from all operational events
- **Key service:** CloudFormation, AWS Config, CloudWatch

### 2. Security
- Implement a strong identity foundation (least privilege)
- Enable traceability (logging & auditing)
- Apply security at all layers
- Automate security best practices
- Protect data in transit and at rest
- **Key services:** IAM, CloudTrail, KMS, Security Hub

### 3. Reliability
- Automatically recover from failure
- Test recovery procedures
- Scale horizontally to increase aggregate availability
- Stop guessing capacity
- Manage change in automation
- **Key services:** Auto Scaling, CloudWatch, Multi-AZ, Route 53

### 4. Performance Efficiency
- Use serverless architectures
- Go global in minutes
- Use the right technology approach for your workload
- Experiment more often
- **Key services:** Lambda, Auto Scaling, ElastiCache, CloudFront

### 5. Cost Optimization
- Implement cloud financial management
- Adopt a consumption model
- Measure overall efficiency
- Stop spending money on undifferentiated heavy lifting
- Analyze and attribute expenditure
- **Key services:** Cost Explorer, Budgets, Reserved Instances, Spot Instances

### 6. Sustainability
- Understand your impact
- Establish sustainability goals
- Maximize utilization
- Use managed and efficient services
- Reduce downstream impact
- **Key services:** EC2 Auto Scaling, Graviton instances, serverless

---

## AWS Cloud Adoption Framework (CAF) — 6 Perspectives

| Perspective | Focus Area | Stakeholders |
|------------|-----------|--------------|
| **Business** | Cloud investments accelerate business outcomes | CEO, CFO, COO, CIO |
| **People** | Organizational change management, skills, culture | CIO, COO, CTO, HR |
| **Governance** | Orchestrate cloud initiatives, maximize value, minimize risk | CIO, CTO, CFO, CDO |
| **Platform** | Build enterprise-grade cloud platform | CTO, Technology leaders |
| **Security** | Confidentiality, integrity, availability of data | CISO, CCO, Security leads |
| **Operations** | Cloud services delivered to meet business needs | IT Ops, Site Reliability |

---

## 7 Rs of Migration

| Strategy | Description |
|----------|------------|
| **Retire** | Decommission/remove applications no longer needed |
| **Retain** | Keep in source environment (not ready to migrate) |
| **Rehost** | "Lift and shift" — move as-is to cloud |
| **Relocate** | Move to cloud without changes (e.g., VMware Cloud on AWS) |
| **Repurchase** | "Drop and shop" — move to a different product (e.g., move to SaaS) |
| **Replatform** | "Lift, tinker, and shift" — few cloud optimizations, no core changes |
| **Refactor / Re-architect** | Re-imagine using cloud-native features |

> **Exam Tip:** Rehost is the quickest, Refactor is the most cloud-optimized.

---

## Cloud Economics

### TCO (Total Cost of Ownership)
- Compares on-prem vs cloud costs
- Includes: server costs, storage, network, IT labor, facilities, power, cooling
- AWS typically reduces TCO by eliminating capital expenditure

### CapEx vs OpEx

| | CapEx (Capital Expenditure) | OpEx (Operational Expenditure) |
|---|---|---|
| **What** | Upfront purchase of physical assets | Ongoing costs for services |
| **Model** | On-premises data centers | Cloud pay-as-you-go |
| **Tax** | Depreciated over time | Deducted in the year incurred |
| **Risk** | Over/under-provisioning | Pay only for what you use |

### Right-Sizing
- Match instance types and sizes to workload requirements
- Use CloudWatch metrics to identify underutilized resources
- Continuously review — right-sizing is an ongoing process

---

## Elasticity vs Scalability

| Concept | Definition | Example |
|---------|-----------|---------|
| **Elasticity** | Ability to automatically acquire/release resources based on demand (scale in AND out) | Auto Scaling adding/removing EC2 instances during traffic spikes |
| **Scalability** | Ability to accommodate growth (scale up OR out) | Moving from a small to large instance (vertical), adding more instances (horizontal) |

- **Vertical Scaling (Scale Up):** Increase size of a single resource (e.g., t2.micro → t2.xlarge)
- **Horizontal Scaling (Scale Out):** Add more resources of the same type (e.g., more EC2 instances)

> **Exam Tip:** Elasticity = automatic + bidirectional. Scalability = ability to handle growth.

---

## High Availability vs Fault Tolerance

| Concept | Definition | Goal | Example |
|---------|-----------|------|---------|
| **High Availability (HA)** | System remains accessible with minimal downtime | Minimize downtime (e.g., 99.99%) | Multi-AZ RDS, ALB across AZs |
| **Fault Tolerance (FT)** | System continues operating without interruption despite component failures | Zero downtime | S3 (11 9's durability), DynamoDB global tables |

- HA may have brief interruptions during failover
- FT has redundant components — no interruption at all
- FT is more expensive and complex than HA

> **Exam Tip:** HA ≈ "recover quickly." FT ≈ "never go down."

---

## Quick Recall

- Cloud = on-demand delivery of IT resources over the internet with pay-as-you-go pricing
- AWS is responsible for security **OF** the cloud; customer is responsible for security **IN** the cloud
- AWS has 30+ Regions globally, each with multiple Availability Zones
- Serverless = you don't manage any servers (Lambda, Fargate, S3, DynamoDB)
