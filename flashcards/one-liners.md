# One-Liners — Quick Recall Flashcards

> One sentence per service/concept. Perfect for last-minute revision.

---

## Compute
- **EC2** — Virtual servers in the cloud; you manage OS and patching.
- **Lambda** — Run code without servers; pay per request; max 15 minutes.
- **Elastic Beanstalk** — Upload your code and AWS handles deployment, scaling, and monitoring.
- **ECS** — Run Docker containers on AWS with AWS-native orchestration.
- **EKS** — Run Kubernetes on AWS (managed control plane).
- **Fargate** — Run containers without managing the underlying servers.
- **Lightsail** — Simple virtual servers with bundled pricing for small projects.
- **Batch** — Run batch computing workloads on managed compute resources.

## Storage
- **S3** — Object storage with 11 nines durability; unlimited capacity.
- **EBS** — Block storage attached to one EC2 instance; single AZ.
- **EFS** — Shared file storage (NFS) mountable by multiple EC2 instances across AZs.
- **S3 Glacier** — Cheap archival storage; retrieval takes minutes to hours.
- **S3 Glacier Deep Archive** — Cheapest storage; retrieval takes 12–48 hours.
- **Storage Gateway** — Hybrid storage connecting on-premises to AWS cloud storage.

## Database
- **RDS** — Managed relational databases (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB).
- **Aurora** — AWS-built relational DB; 5x MySQL performance; 6 copies across 3 AZs.
- **DynamoDB** — Serverless NoSQL; single-digit millisecond latency; auto-scaling.
- **Redshift** — Data warehouse for analytics and business intelligence queries.
- **ElastiCache** — In-memory caching (Redis or Memcached) for microsecond reads.
- **DMS** — Migrate databases to AWS with minimal downtime.

## Networking
- **VPC** — Your private network in AWS; you control subnets, routing, and security.
- **ELB** — Distributes incoming traffic across multiple targets (EC2, containers, IPs).
- **CloudFront** — CDN that caches content at 400+ edge locations worldwide.
- **Route 53** — DNS service; translates domain names to IP addresses (port 53).
- **Direct Connect** — Dedicated private network connection from on-premises to AWS.
- **VPN** — Encrypted connection over the public internet to your VPC.
- **API Gateway** — Create, publish, and manage APIs at any scale.

## Security
- **IAM** — Manage users, groups, roles, and policies; free and global.
- **Organizations** — Manage multiple AWS accounts; SCPs and consolidated billing.
- **Shield** — DDoS protection; Standard is free, Advanced is paid.
- **WAF** — Web application firewall; blocks SQL injection and XSS at Layer 7.
- **GuardDuty** — Intelligent threat detection using ML on VPC/CloudTrail/DNS logs.
- **KMS** — Create and manage encryption keys for data at rest.
- **Inspector** — Automated vulnerability scanning for EC2, ECR, and Lambda.
- **Artifact** — Self-service access to AWS compliance reports.
- **Security Hub** — Centralized view of security alerts from multiple AWS services.
- **Control Tower** — Set up and govern a multi-account AWS environment.
- **Macie** — Discover and protect sensitive data (PII) in S3.
- **Secrets Manager** — Store and rotate database credentials and API keys.

## Monitoring
- **CloudWatch** — Monitor metrics, collect logs, set alarms; watch performance.
- **CloudTrail** — Log every API call; audit trail of who did what.
- **Config** — Track resource configuration changes; evaluate compliance rules.
- **Trusted Advisor** — Best practice recommendations across 5 categories.

## Management & Governance
- **CloudFormation** — Infrastructure as Code; define resources in JSON/YAML templates.
- **Systems Manager** — Operational management; patch, configure, and run commands on EC2.
- **Auto Scaling** — Automatically adjust capacity based on demand.
- **Well-Architected Tool** — Review workloads against the 6 Well-Architected pillars.
- **Marketplace** — Find, buy, and deploy third-party software on AWS.
- **Backup** — Centralized, automated backup across AWS services.

## Migration
- **Snow Family** — Physical devices (Snowcone, Snowball, Snowmobile) for offline data transfer.
- **Migration Hub** — Track migration progress from multiple AWS and partner tools.
- **DMS** — Migrate databases with minimal downtime; supports heterogeneous migrations.

## Analytics
- **Athena** — Query data in S3 using standard SQL; serverless.
- **Kinesis** — Real-time data streaming and processing.
- **Glue** — Serverless ETL (Extract, Transform, Load) service.
- **QuickSight** — Business intelligence dashboards and visualizations.

## Application Integration
- **SNS** — Pub/sub messaging; push notifications to multiple subscribers.
- **SQS** — Message queue; decouple components; consumers pull messages.
- **EventBridge** — Serverless event bus; route events based on rules.
- **SES** — Send transactional and marketing emails at scale.

## Billing
- **Budgets** — Set spending thresholds and receive alerts.
- **Cost Explorer** — Visualize and analyze AWS spending over time.
- **Pricing Calculator** — Estimate costs before using AWS services.

## Concepts
- **Shared Responsibility** — AWS secures the cloud; you secure what's in the cloud.
- **Well-Architected Framework** — 6 pillars: OpEx, Security, Reliability, PerfEff, CostOpt, Sustainability.
- **CAF** — 6 perspectives for cloud adoption: Business, People, Governance, Platform, Security, Operations.
- **Regions** — Geographic areas with 2+ AZs; data stays in the Region you choose.
- **Availability Zones** — Isolated data centers within a Region for high availability.
- **Edge Locations** — 400+ CDN endpoints for CloudFront and Route 53.
