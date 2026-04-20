# AWS Service Index — CLF-C02

> Master index of all AWS services covered in this repository, organized by category with links to detailed service files.

---

## Compute

| Service | Description | File |
|---------|-------------|------|
| Amazon EC2 | Virtual servers in the cloud | [ec2.md](../services/compute/ec2.md) |
| AWS Lambda | Serverless compute, event-driven | [lambda.md](../services/compute/lambda.md) |
| AWS Elastic Beanstalk | PaaS for deploying apps | [elastic-beanstalk.md](../services/compute/elastic-beanstalk.md) |
| Amazon ECS | Container orchestration | [ecs.md](../services/compute/ecs.md) |
| Amazon EKS | Managed Kubernetes | [eks.md](../services/compute/eks.md) |
| AWS Fargate | Serverless containers | [fargate.md](../services/compute/fargate.md) |
| Amazon Lightsail | Simple virtual servers | [lightsail.md](../services/compute/lightsail.md) |
| AWS Batch | Batch computing workloads | [batch.md](../services/compute/batch.md) |

## Storage

| Service | Description | File |
|---------|-------------|------|
| Amazon S3 | Object storage | [s3.md](../services/storage/s3.md) |
| Amazon EBS | Block storage for EC2 | [ebs.md](../services/storage/ebs.md) |
| Amazon EFS | Shared file storage (NFS) | [efs.md](../services/storage/efs.md) |
| Amazon S3 Glacier | Archival storage | [s3-glacier.md](../services/storage/s3-glacier.md) |
| AWS Storage Gateway | Hybrid cloud storage | [storage-gateway.md](../services/storage/storage-gateway.md) |

## Database

| Service | Description | File |
|---------|-------------|------|
| Amazon RDS | Managed relational databases | [rds.md](../services/database/rds.md) |
| Amazon Aurora | High-performance relational DB | [aurora.md](../services/database/aurora.md) |
| Amazon DynamoDB | NoSQL key-value database | [dynamodb.md](../services/database/dynamodb.md) |
| Amazon Redshift | Data warehouse | [redshift.md](../services/database/redshift.md) |
| Amazon ElastiCache | In-memory caching | [elasticache.md](../services/database/elasticache.md) |
| AWS Database Migration Service | Database migration | [dms.md](../services/database/dms.md) |

## Networking

| Service | Description | File |
|---------|-------------|------|
| Amazon VPC | Virtual private cloud | [vpc.md](../services/networking/vpc.md) |
| Elastic Load Balancing | Traffic distribution | [elb.md](../services/networking/elb.md) |
| Amazon CloudFront | Content delivery network | [cloudfront.md](../services/networking/cloudfront.md) |
| Amazon Route 53 | DNS service | [route53.md](../services/networking/route53.md) |
| AWS Direct Connect | Dedicated network connection | [direct-connect.md](../services/networking/direct-connect.md) |
| AWS VPN | Encrypted network connection | [vpn.md](../services/networking/vpn.md) |
| Amazon API Gateway | API management | [api-gateway.md](../services/networking/api-gateway.md) |

## Security

| Service | Description | File |
|---------|-------------|------|
| AWS IAM | Identity and access management | [iam.md](../services/security/iam.md) |
| AWS Organizations | Multi-account management | [organizations.md](../services/security/organizations.md) |
| AWS Shield | DDoS protection | [shield.md](../services/security/shield.md) |
| AWS WAF | Web application firewall | [waf.md](../services/security/waf.md) |
| Amazon GuardDuty | Threat detection | [guardduty.md](../services/security/guardduty.md) |
| AWS KMS | Key management | [kms.md](../services/security/kms.md) |
| Amazon Inspector | Vulnerability scanning | [inspector.md](../services/security/inspector.md) |
| AWS Artifact | Compliance reports | [artifact.md](../services/security/artifact.md) |
| AWS Security Hub | Central security view | [security-hub.md](../services/security/security-hub.md) |
| AWS Control Tower | Multi-account governance | [control-tower.md](../services/security/control-tower.md) |
| Amazon Macie | Sensitive data discovery | [macie.md](../services/security/macie.md) |

## Monitoring and Management

| Service | Description | File |
|---------|-------------|------|
| Amazon CloudWatch | Monitoring and observability | [cloudwatch.md](../services/monitoring/cloudwatch.md) |
| AWS CloudTrail | API activity logging | [cloudtrail.md](../services/monitoring/cloudtrail.md) |
| AWS Config | Resource configuration tracking | [config.md](../services/monitoring/config.md) |
| AWS Trusted Advisor | Best practice recommendations | [trusted-advisor.md](../services/monitoring/trusted-advisor.md) |

## Management and Governance

| Service | Description | File |
|---------|-------------|------|
| AWS CloudFormation | Infrastructure as Code | [cloudformation.md](../services/management-governance/cloudformation.md) |
| AWS Systems Manager | Operational management | [systems-manager.md](../services/management-governance/systems-manager.md) |
| AWS Auto Scaling | Automatic capacity adjustment | [auto-scaling.md](../services/management-governance/auto-scaling.md) |
| AWS Well-Architected Tool | Architecture review | [well-architected-tool.md](../services/management-governance/well-architected-tool.md) |
| AWS Marketplace | Third-party software catalog | [marketplace.md](../services/management-governance/marketplace.md) |
| AWS Backup | Centralized backup | [backup.md](../services/management-governance/backup.md) |

## Migration and Transfer

| Service | Description | File |
|---------|-------------|------|
| AWS Snow Family | Physical data transfer | [snow-family.md](../services/migration/snow-family.md) |
| AWS Migration Hub | Migration tracking | [migration-hub.md](../services/migration/migration-hub.md) |

## Analytics

| Service | Description | File |
|---------|-------------|------|
| Amazon Athena | Query S3 data with SQL | [athena.md](../services/analytics/athena.md) |
| Amazon Kinesis | Real-time data streaming | [kinesis.md](../services/analytics/kinesis.md) |
| AWS Glue | ETL service | [glue.md](../services/analytics/glue.md) |
| Amazon QuickSight | Business intelligence | [quicksight.md](../services/analytics/quicksight.md) |

## Application Integration

| Service | Description | File |
|---------|-------------|------|
| Amazon SNS | Pub/sub messaging | [sns.md](../services/end-user-and-business-apps/sns.md) |
| Amazon SQS | Message queuing | [sqs.md](../services/end-user-and-business-apps/sqs.md) |
| Amazon EventBridge | Event bus | [eventbridge.md](../services/end-user-and-business-apps/eventbridge.md) |
| Amazon SES | Email sending | [ses.md](../services/end-user-and-business-apps/ses.md) |

## Billing and Cost Management

| Service | Description | File |
|---------|-------------|------|
| AWS Budgets | Budget alerts and tracking | [budgets.md](../services/management-governance/budgets.md) |
| AWS Cost Explorer | Cost analysis | [cost-explorer.md](../services/management-governance/cost-explorer.md) |
| AWS Pricing Calculator | Cost estimation | [pricing-calculator.md](../services/management-governance/pricing-calculator.md) |

## Concepts and Frameworks

| Topic | Description | File |
|-------|-------------|------|
| AWS Shared Responsibility Model | Security responsibility division | [shared-responsibility.md](../cheatsheets/shared-responsibility-model.md) |
| AWS Cloud Adoption Framework | Migration framework | [caf.md](../knowledge-base/01-cloud-concepts/caf.md) |
| AWS Well-Architected Framework | Architecture best practices | [well-architected.md](../cheatsheets/well-architected-framework.md) |
| AWS Support Plans | Support tiers | [support-plans.md](../cheatsheets/support-plans.md) |
| AWS Regions, AZs, Edge Locations | Global infrastructure | [global-infrastructure.md](../cheatsheets/aws-global-infrastructure.md) |

---

**Total services/features covered: 57+**
