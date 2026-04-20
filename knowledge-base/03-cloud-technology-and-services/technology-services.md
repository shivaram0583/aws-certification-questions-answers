# Domain 3: Cloud Technology and Services — Revision Notes

---

## AWS Global Infrastructure

| Component | Description | Key Points |
|-----------|------------|------------|
| **Regions** | Geographic areas with multiple data centers | 30+ Regions globally; choose based on compliance, latency, service availability, pricing |
| **Availability Zones (AZs)** | One or more discrete data centers within a Region | Each Region has 2–6 AZs; connected with low-latency links; deploy across AZs for HA |
| **Edge Locations** | Endpoints for caching content closer to users | Used by CloudFront and Route 53; 400+ globally; far more than Regions |
| **Local Zones** | AWS infrastructure closer to large populations | Extension of a Region for ultra-low latency (e.g., gaming, media) |
| **Wavelength Zones** | AWS infrastructure embedded at telecom 5G networks | Ultra-low latency for mobile/5G applications |
| **AWS Outposts** | AWS infrastructure on-premises | Fully managed; same APIs/tools as in the cloud |

> **Exam Tip:** Edge Locations > AZs > Regions (by count). Deploying across AZs = high availability. Deploying across Regions = disaster recovery.

---

## Ways to Access AWS

| Method | Description |
|--------|------------|
| **AWS Management Console** | Web-based GUI; best for learning and exploration |
| **AWS CLI** | Command-line tool; scriptable, available on Windows/Mac/Linux |
| **AWS SDKs** | Language-specific APIs (Python/Boto3, Java, JS, etc.); for programmatic access |
| **AWS CloudShell** | Browser-based shell with pre-authenticated CLI access |

---

## Compute Services

| Service | Type | Use Case | Key Points |
|---------|------|----------|------------|
| **EC2** | Virtual servers | Full control over OS, custom apps | Instance types, AMIs, key pairs, user data |
| **Lambda** | Serverless functions | Event-driven, short-lived tasks | Max 15 min, pay per invocation + duration, auto-scales |
| **Elastic Beanstalk** | PaaS | Deploy web apps (Java, .NET, Python, Node, Docker) | Manages infra automatically; you upload code |
| **ECS** | Container orchestration | Run Docker containers on EC2 or Fargate | AWS-native container service |
| **EKS** | Kubernetes (managed) | Run Kubernetes workloads | Open-source compatible; more complex than ECS |
| **Fargate** | Serverless containers | Containers without managing servers | Works with ECS and EKS; pay per vCPU + memory |
| **Lightsail** | Simple compute | Simple websites, dev/test environments | Fixed monthly pricing; easiest compute option |
| **AWS Batch** | Batch processing | Large-scale batch computing workloads | Fully managed; provisions optimal compute resources |

### Quick Differentiators
- **Full control of server** → EC2
- **No servers at all (code only)** → Lambda
- **Just deploy my code** → Elastic Beanstalk
- **Run containers** → ECS/EKS (with EC2 or Fargate)
- **Simplest option for small websites** → Lightsail

---

## Storage Services

| Service | Type | Use Case | Key Points |
|---------|------|----------|------------|
| **S3** | Object storage | Files, backups, static websites, data lakes | 11 9's durability; unlimited storage; storage classes |
| **EBS** | Block storage | EC2 boot volumes, databases | Attached to single EC2 in one AZ; snapshots for backup |
| **EFS** | File storage (NFS) | Shared file system across EC2 instances | Multi-AZ; Linux only; auto-scales |
| **S3 Glacier** | Archive storage | Long-term archival, compliance data | Lowest cost; retrieval: minutes to hours |
| **Storage Gateway** | Hybrid storage | Connect on-prem to cloud storage | File, Volume, and Tape gateway types |

### S3 Storage Classes

| Class | Use Case | Availability |
|-------|----------|-------------|
| **S3 Standard** | Frequently accessed data | 99.99% |
| **S3 Intelligent-Tiering** | Unknown/changing access patterns | 99.9% |
| **S3 Standard-IA** | Infrequent access, rapid retrieval | 99.9% |
| **S3 One Zone-IA** | Infrequent, non-critical, single AZ | 99.5% |
| **S3 Glacier Instant Retrieval** | Archive with millisecond access | 99.9% |
| **S3 Glacier Flexible Retrieval** | Archive, minutes to hours retrieval | 99.99% |
| **S3 Glacier Deep Archive** | Lowest cost, 12–48 hour retrieval | 99.99% |

> **Exam Tip:** EBS = single AZ, single EC2. EFS = multi-AZ, shared. S3 = object (not file system), unlimited.

---

## Database Services

| Service | Type | Use Case | Key Points |
|---------|------|----------|------------|
| **RDS** | Relational (managed) | MySQL, PostgreSQL, MariaDB, Oracle, SQL Server | Multi-AZ for HA; Read Replicas for performance |
| **Aurora** | Relational (AWS-built) | MySQL/PostgreSQL compatible, high performance | 5x MySQL, 3x PostgreSQL performance; auto-scales storage |
| **DynamoDB** | NoSQL (key-value) | Low-latency, high-scale apps | Serverless; single-digit ms latency; global tables |
| **Redshift** | Data warehouse | Analytics, BI, OLAP | Columnar storage; SQL-based; not for transactional |
| **ElastiCache** | In-memory cache | Caching, session management | Redis or Memcached; microsecond latency |
| **DMS** | Database Migration | Migrate databases to AWS | Source stays online during migration; supports heterogeneous migrations |

### Quick Differentiators
- **SQL database, managed** → RDS or Aurora
- **NoSQL, serverless, fast** → DynamoDB
- **Analytics/warehousing** → Redshift
- **Speed up reads/caching** → ElastiCache
- **Migrate database** → DMS

---

## Networking Services

| Service | Purpose | Key Points |
|---------|---------|------------|
| **VPC** | Isolated virtual network | Subnets (public/private), route tables, internet gateway, NAT gateway |
| **ELB** | Distribute traffic | ALB (Layer 7/HTTP), NLB (Layer 4/TCP), GLB (Layer 3/appliances) |
| **CloudFront** | CDN | Caches content at edge locations; works with S3, ALB; DDoS protection |
| **Route 53** | DNS | Domain registration, routing policies, health checks; 100% SLA |
| **Direct Connect** | Dedicated private connection | On-prem to AWS; consistent bandwidth; NOT over internet |
| **VPN** | Encrypted tunnel over internet | Site-to-Site VPN or Client VPN; cheaper than Direct Connect |
| **API Gateway** | Managed API service | Create, publish, maintain REST/WebSocket APIs; works with Lambda |

### VPC Components Quick Reference

| Component | Purpose |
|-----------|---------|
| **Internet Gateway** | Allows public internet access for VPC resources |
| **NAT Gateway** | Allows private subnet resources to access internet (outbound only) |
| **Security Groups** | Stateful firewall at instance level (allow rules only) |
| **NACLs** | Stateless firewall at subnet level (allow + deny rules) |
| **VPC Peering** | Connect two VPCs privately (non-transitive) |
| **Transit Gateway** | Hub-and-spoke model to connect multiple VPCs and on-prem |
| **VPC Endpoints** | Private access to AWS services without traversing internet |

> **Exam Tip:** Direct Connect = private, dedicated, consistent. VPN = encrypted, over internet, quick to set up. CloudFront = "faster content delivery" / "low latency globally."

---

## Management & Governance Services

| Service | Purpose | Key Points |
|---------|---------|------------|
| **CloudFormation** | Infrastructure as Code (IaC) | JSON/YAML templates; repeatable, version-controlled deployments |
| **Systems Manager** | Operations management | Patch management, parameter store, session manager, run command |
| **Auto Scaling** | Automatic scaling | Scale EC2, ECS, DynamoDB based on demand; ensures desired capacity |
| **Trusted Advisor** | Best practice checks | Cost optimization, security, fault tolerance, performance, service limits |
| **AWS Config** | Configuration compliance | Track resource configs over time; compliance rules; remediation |
| **AWS Well-Architected Tool** | Architecture review | Assess workloads against the 6 pillars |

---

## Monitoring & Logging

| Service | What It Does | Key Distinction |
|---------|-------------|-----------------|
| **CloudWatch** | Monitoring & observability | Metrics, alarms, logs, dashboards — "How is it performing?" |
| **CloudTrail** | API activity logging | Who did what, when — governance & audit |
| **AWS Config** | Configuration tracking | What changed over time — compliance |

### CloudWatch Key Features
- **Metrics:** CPU, network, custom metrics
- **Alarms:** Trigger actions (Auto Scaling, SNS) based on thresholds
- **Logs:** Collect and analyze log data
- **Dashboards:** Visualize metrics in real time

> **Exam Tip:** CloudWatch = performance monitoring. CloudTrail = audit trail. Config = configuration history and compliance.

---

## Application Integration

| Service | Type | Use Case | Key Points |
|---------|------|----------|------------|
| **SNS** | Pub/Sub messaging | Send notifications (email, SMS, Lambda) | One-to-many; push-based |
| **SQS** | Message queue | Decouple microservices | One-to-one; pull-based; at-least-once delivery |
| **EventBridge** | Event bus | Route events between AWS services and SaaS | Serverless; event-driven architectures |

> **Exam Tip:** SNS = "push notifications to many subscribers." SQS = "decouple, queue messages." EventBridge = "event-driven routing/rules."

---

## Analytics Services

| Service | Purpose | Key Points |
|---------|---------|------------|
| **Athena** | Query S3 with SQL | Serverless; pay per query; no infrastructure to manage |
| **Kinesis** | Real-time streaming data | Ingest and process streaming data in real time |
| **Glue** | ETL (Extract, Transform, Load) | Serverless; data catalog; prepare data for analytics |
| **QuickSight** | Business Intelligence (BI) | Serverless dashboards and visualizations |
| **Redshift** | Data warehouse | Petabyte-scale analytics; SQL-based |

> **Exam Tip:** "Query data in S3" = Athena. "Real-time data" = Kinesis. "ETL" = Glue. "Dashboards/BI" = QuickSight.

---

## Migration Services

| Service | Purpose | Key Points |
|---------|---------|------------|
| **Snow Family** | Offline data transfer | Snowcone (8–14 TB), Snowball Edge (80 TB), Snowmobile (100 PB) |
| **DMS** | Database migration | Supports homogeneous and heterogeneous migrations; SCT for schema conversion |
| **Migration Hub** | Track migrations | Single place to track progress across multiple tools |

### Snow Family Quick Reference

| Device | Storage | Use Case |
|--------|---------|----------|
| **Snowcone** | 8 TB usable (HDD) / 14 TB (SSD) | Edge computing, small data transfers |
| **Snowball Edge Storage** | 80 TB | Large data transfers, edge storage |
| **Snowball Edge Compute** | 80 TB + compute | Edge computing with local processing |
| **Snowmobile** | 100 PB | Exabyte-scale data transfer (literal truck) |

---

## Exam Tips Summary

- **Global services:** IAM, Route 53, CloudFront, WAF, Shield, Organizations
- **Regional services:** Most others (EC2, S3, Lambda, RDS, etc.)
- Know the difference between **managed** (RDS, DynamoDB) and **unmanaged** (EC2 self-hosted DB)
- **Serverless** services = Lambda, Fargate, S3, DynamoDB, Aurora Serverless, Athena, SQS, SNS
- If a question says "no infrastructure to manage" → think serverless
- If a question says "petabytes of data to migrate offline" → Snow Family
- **Elastic Beanstalk** = developer-focused PaaS (you control code, AWS controls infra)
- **CloudFormation** = infrastructure-focused IaC (templates define everything)
