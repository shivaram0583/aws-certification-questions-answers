# CLF-C02 Exam Domains

> Official exam domain breakdown for the AWS Certified Cloud Practitioner (CLF-C02) exam.

---

## Exam Overview

| Detail | Value |
|--------|-------|
| Exam code | CLF-C02 |
| Format | Multiple choice, multiple response |
| Number of questions | 65 (50 scored + 15 unscored) |
| Duration | 90 minutes |
| Passing score | 700 / 1000 |
| Cost | $100 USD |
| Delivery | Pearson VUE (testing center or online proctored) |
| Languages | English, Japanese, Korean, Simplified Chinese, and more |
| Validity | 3 years |

---

## Domain 1: Cloud Concepts (24%)

### 1.1 Define the benefits of the AWS Cloud
- Value proposition of migrating to the cloud
- High availability, elasticity, agility, scalability
- Global reach and deployment in minutes
- Economies of scale
- Trade capital expense (CapEx) for operational expense (OpEx)

### 1.2 Identify design principles of the AWS Cloud
- Well-Architected Framework pillars:
  - Operational Excellence
  - Security
  - Reliability
  - Performance Efficiency
  - Cost Optimization
  - Sustainability
- Design for failure
- Decouple components
- Think parallel
- Implement elasticity

### 1.3 Understand the benefits of and strategies for migration to the AWS Cloud
- Cloud Adoption Framework (AWS CAF) perspectives:
  - Business, People, Governance, Platform, Security, Operations
- Migration strategies (7 Rs):
  - Rehost, Replatform, Refactor, Repurchase, Retain, Retire, Relocate
- Benefits: cost savings, agility, resilience

### 1.4 Understand concepts of cloud economics
- Total Cost of Ownership (TCO)
- Right-sizing
- Automation benefits
- Managed services reduce operational overhead
- Pay-as-you-go pricing
- Reserved capacity for predictable workloads

---

## Domain 2: Security and Compliance (30%)

### 2.1 Understand the AWS Shared Responsibility Model
- **AWS responsibility ("Security OF the cloud"):** physical infrastructure, hardware, networking, managed services infrastructure
- **Customer responsibility ("Security IN the cloud"):** data, IAM, OS patching (EC2), firewall/network config, encryption
- Shared controls: patch management, configuration management, awareness/training

### 2.2 Understand AWS Cloud security, governance, and compliance concepts
- AWS compliance programs (SOC, PCI DSS, HIPAA, FedRAMP, GDPR)
- AWS Artifact for compliance reports
- AWS Config for compliance auditing
- AWS Audit Manager
- Data residency and sovereignty
- Encryption at rest and in transit

### 2.3 Identify AWS access management capabilities
- IAM: Users, Groups, Roles, Policies
- Root account best practices (MFA, don't use for daily tasks)
- Principle of Least Privilege
- IAM Identity Center (AWS SSO)
- Multi-Factor Authentication (MFA)
- Federation and identity providers

### 2.4 Identify components and resources for security
- Security services: Shield, WAF, GuardDuty, Inspector, Macie, Security Hub
- KMS for key management
- CloudTrail for API logging
- VPC security: Security Groups, NACLs
- AWS Certificate Manager (ACM)
- DDoS protection strategies

---

## Domain 3: Cloud Technology and Services (34%)

### 3.1 Define methods of deploying and operating in the AWS Cloud
- Programmatic access: CLI, SDKs, APIs
- AWS Management Console
- Infrastructure as Code: CloudFormation
- Deployment models: single Region, multi-Region, hybrid
- AWS Elastic Beanstalk for easy deployments

### 3.2 Define the AWS global infrastructure
- Regions, Availability Zones, Edge Locations
- Choosing a Region: compliance, latency, service availability, cost
- Content delivery: CloudFront
- Regional vs global services (IAM is global, EC2 is regional)

### 3.3 Identify AWS compute services
- EC2 (instance types, pricing models)
- Lambda (serverless, event-driven)
- ECS, EKS, Fargate (containers)
- Elastic Beanstalk (PaaS)
- Lightsail (simple web apps)
- AWS Batch

### 3.4 Identify AWS database services
- RDS (relational, managed, multi-AZ, read replicas)
- Aurora (MySQL/PostgreSQL compatible, high performance)
- DynamoDB (NoSQL, key-value, serverless)
- Redshift (data warehouse)
- ElastiCache (in-memory caching)
- DocumentDB, Neptune, QLDB, Keyspaces

### 3.5 Identify AWS networking services
- VPC (subnets, route tables, internet gateway, NAT gateway)
- Security Groups (stateful) vs NACLs (stateless)
- Elastic Load Balancing (ALB, NLB, CLB)
- CloudFront (CDN)
- Route 53 (DNS)
- Direct Connect, VPN, Transit Gateway
- API Gateway

### 3.6 Identify AWS storage services
- S3 (object storage, storage classes)
- EBS (block storage for EC2)
- EFS (file storage, NFS)
- S3 Glacier / Glacier Deep Archive (archival)
- Storage Gateway (hybrid)
- FSx (Windows/Lustre file systems)

### 3.7 Identify AWS AI/ML and analytics services
- Athena, EMR, Kinesis, QuickSight, Glue
- SageMaker, Rekognition, Comprehend, Polly, Lex, Translate, Transcribe
- Textract, Forecast, Personalize

### 3.8 Identify other AWS services
- Application integration: SNS, SQS, EventBridge, Step Functions
- Customer engagement: SES, Connect
- Developer tools: CodeCommit, CodeBuild, CodeDeploy, CodePipeline
- Management: Systems Manager, CloudFormation, Trusted Advisor

---

## Domain 4: Billing, Pricing, and Support (12%)

### 4.1 Compare AWS pricing models
- On-Demand, Reserved Instances, Spot Instances, Savings Plans
- Data transfer pricing basics
- Free Tier: 12-month, always free, trials
- Per-second/per-hour billing

### 4.2 Understand resources for billing, budget, and cost management
- AWS Budgets (set alerts)
- AWS Cost Explorer (analyze spending)
- AWS Pricing Calculator (estimate costs)
- AWS Cost and Usage Report
- Consolidated billing with AWS Organizations
- Cost allocation tags

### 4.3 Identify AWS technical resources and AWS Support options
- Support Plans: Basic, Developer, Business, Enterprise On-Ramp, Enterprise
- Trusted Advisor (core checks on Basic, full on Business+)
- AWS Personal Health Dashboard
- AWS re:Post (community forum)
- AWS Knowledge Center
- AWS Professional Services, Partner Network (APN)
- Technical Account Manager (TAM) — Enterprise only

---

## Domain Weight Strategy

| Domain | Weight | Approximate Scored Questions |
|--------|--------|-----|
| Domain 1: Cloud Concepts | 24% | ~12 |
| Domain 2: Security and Compliance | 30% | ~15 |
| Domain 3: Cloud Technology and Services | 34% | ~17 |
| Domain 4: Billing, Pricing, and Support | 12% | ~6 |

**Priority order for study:** Domain 3 → Domain 2 → Domain 1 → Domain 4

> **Tip:** Domain 3 and Domain 2 together account for 64% of the exam. Focus your deepest study here.
