# Service Comparisons Cheatsheet

> Side-by-side comparisons of commonly confused AWS services for CLF-C02.

---

## Compute Comparisons

### EC2 vs Lambda vs Elastic Beanstalk vs Fargate

| Feature | EC2 | Lambda | Elastic Beanstalk | Fargate |
|---------|-----|--------|-------------------|---------|
| **Type** | IaaS (virtual server) | Serverless functions | PaaS (managed platform) | Serverless containers |
| **Server management** | You manage everything | No server management | AWS manages infra | No server management |
| **Scaling** | Manual or Auto Scaling | Automatic | Automatic | Automatic |
| **Pricing** | Per hour/second | Per request + duration | EC2/other resource costs | Per vCPU + memory/second |
| **Max runtime** | Unlimited | 15 minutes | Unlimited | Unlimited |
| **Use case** | Full control needed | Event-driven, short tasks | Quick app deployment | Containerized apps |
| **OS patching** | Customer | AWS | AWS | AWS |

### ECS vs EKS vs Fargate

| Feature | ECS | EKS | Fargate |
|---------|-----|-----|---------|
| **What** | AWS container orchestration | Managed Kubernetes | Serverless compute for containers |
| **Integration** | Deep AWS integration | Standard Kubernetes | Works with ECS and EKS |
| **EC2 instances** | You manage (or use Fargate) | You manage (or use Fargate) | No EC2 management |
| **Best for** | AWS-native container workloads | Kubernetes users | No-infrastructure container workloads |

---

## Storage Comparisons

### S3 vs EBS vs EFS

| Feature | S3 | EBS | EFS |
|---------|-----|-----|-----|
| **Type** | Object storage | Block storage | File storage (NFS) |
| **Access** | HTTP API | Attached to one EC2 | Mounted by multiple EC2 |
| **Scope** | Regional (global namespace) | Single AZ | Multi-AZ |
| **Durability** | 11 nines | 99.999% | 11 nines |
| **Use case** | Static files, backups, data lakes | OS disk, databases | Shared file system |
| **Max size** | Unlimited (5 TB per object) | 64 TB per volume | Petabyte scale |
| **Pricing** | Per GB stored + requests | Per GB provisioned | Per GB used |

### S3 Storage Classes Quick Comparison

| Class | Access Frequency | Retrieval Time | Min Duration |
|-------|-----------------|----------------|-------------|
| Standard | Frequent | Immediate | None |
| Intelligent-Tiering | Changing/unknown | Automatic | None |
| Standard-IA | Infrequent | Immediate | 30 days |
| One Zone-IA | Infrequent, non-critical | Immediate | 30 days |
| Glacier Instant Retrieval | Archive, fast access | Milliseconds | 90 days |
| Glacier Flexible Retrieval | Archive | Minutes–hours | 90 days |
| Glacier Deep Archive | Long-term archive | 12–48 hours | 180 days |

---

## Database Comparisons

### RDS vs Aurora vs DynamoDB vs Redshift

| Feature | RDS | Aurora | DynamoDB | Redshift |
|---------|-----|--------|----------|----------|
| **Type** | Relational (SQL) | Relational (SQL) | NoSQL (key-value) | Data warehouse |
| **Managed** | Semi-managed | Fully managed | Serverless | Managed |
| **Performance** | Standard | 5x MySQL, 3x PostgreSQL | Single-digit ms | Columnar, fast analytics |
| **Scaling** | Vertical | Vertical + storage auto-scales | Horizontal, automatic | Node-based |
| **Multi-AZ** | Optional | Built-in (6 copies, 3 AZs) | Built-in | Single AZ (multi-AZ preview) |
| **Use case** | Traditional SQL apps | High-performance SQL | High-throughput, simple queries | Analytics, BI |
| **Serverless option** | No | Aurora Serverless | Yes (default) | Redshift Serverless |

### ElastiCache vs DAX

| Feature | ElastiCache | DAX |
|---------|-------------|-----|
| **What** | General-purpose in-memory cache | DynamoDB-specific cache |
| **Engines** | Redis, Memcached | DynamoDB accelerator |
| **Use with** | Any application/database | DynamoDB only |
| **Latency** | Microseconds | Microseconds |

---

## Security Comparisons

### Shield vs WAF vs GuardDuty vs Inspector

| Feature | Shield | WAF | GuardDuty | Inspector |
|---------|--------|-----|-----------|-----------|
| **Protection** | DDoS attacks | Web exploits (L7) | Threats from log analysis | Software vulnerabilities |
| **How** | Network/transport layer | Rules for HTTP/HTTPS | ML on logs | Automated scanning |
| **Scope** | Layer 3/4 (and L7 with Advanced) | Layer 7 | Account-wide | EC2, ECR, Lambda |
| **Pricing** | Standard = free; Advanced = paid | Per rule + requests | Per event analyzed | Per scan |
| **Examples** | SYN floods, UDP reflection | SQL injection, XSS | Crypto mining, compromised instances | CVE scanning, network reachability |

### IAM vs Organizations vs Control Tower

| Feature | IAM | Organizations | Control Tower |
|---------|-----|---------------|---------------|
| **Scope** | Single account | Multi-account | Multi-account |
| **What** | Users, groups, roles, policies | Account management + SCPs | Governance + guardrails |
| **Policies** | IAM policies (grant permissions) | SCPs (restrict permissions) | Preventive + detective guardrails |
| **Billing** | N/A | Consolidated billing | N/A (uses Organizations) |

---

## Monitoring Comparisons

### CloudTrail vs CloudWatch vs Config

| Feature | CloudTrail | CloudWatch | Config |
|---------|-----------|------------|--------|
| **Purpose** | Audit API calls | Monitor performance | Track resource configuration |
| **Answers** | Who did what, when | How is the system performing | What changed in resource config |
| **Data type** | API call logs | Metrics, logs, alarms | Configuration snapshots |
| **Use case** | Security audit, compliance | Performance monitoring, alerting | Compliance, drift detection |
| **Default** | 90 days event history (free) | Basic monitoring (free) | Must be enabled |

---

## Messaging Comparisons

### SNS vs SQS vs EventBridge

| Feature | SNS | SQS | EventBridge |
|---------|-----|-----|-------------|
| **Pattern** | Pub/Sub | Queue | Event bus |
| **Delivery** | Push to subscribers | Pull by consumers | Rule-based routing |
| **Subscribers** | Email, SMS, HTTP, Lambda, SQS | EC2, Lambda poll the queue | 20+ AWS targets |
| **Use case** | Fan-out notifications | Decouple sender/receiver | Event-driven architectures |
| **Message retention** | No persistence | Up to 14 days | 24 hours (default) |
| **Ordering** | FIFO topic available | FIFO queue available | Ordered within partition |
