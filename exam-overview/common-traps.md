# Common Traps — CLF-C02

> Frequently tested confusion points on the AWS Cloud Practitioner exam. Study these carefully.

---

## 1. CloudTrail vs CloudWatch vs Config

| Service | Purpose | Remember |
|---------|---------|----------|
| **CloudTrail** | Records API calls (who did what, when) | "Trail" = trail of actions = audit log |
| **CloudWatch** | Monitors metrics, logs, and alarms | "Watch" = watching performance |
| **AWS Config** | Records resource configuration changes and compliance | "Config" = configuration history |

**Trap:** A question asks about "monitoring an EC2 instance's CPU usage" — answer is **CloudWatch**, not CloudTrail.
**Trap:** A question asks about "who terminated an EC2 instance" — answer is **CloudTrail**, not CloudWatch.

---

## 2. Security Groups vs NACLs

| Feature | Security Group | NACL |
|---------|---------------|------|
| Level | Instance level | Subnet level |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (must explicitly allow return traffic) |
| Rules | Allow rules only | Allow AND deny rules |
| Default | Denies all inbound, allows all outbound | Allows all inbound and outbound |
| Evaluation | All rules evaluated together | Rules evaluated in order (lowest number first) |

**Trap:** "Which acts as a firewall at the subnet level?" — **NACL**, not Security Group.

---

## 3. S3 Storage Classes

| Class | Use Case | Retrieval |
|-------|----------|-----------|
| S3 Standard | Frequently accessed | Immediate |
| S3 Standard-IA | Infrequently accessed, rapid retrieval needed | Immediate (retrieval fee) |
| S3 One Zone-IA | Infrequent, non-critical, single AZ | Immediate (retrieval fee) |
| S3 Intelligent-Tiering | Unknown access patterns | Automatic, no retrieval fee |
| S3 Glacier Instant Retrieval | Archive with millisecond access | Milliseconds |
| S3 Glacier Flexible Retrieval | Archive, minutes to hours | Minutes to hours |
| S3 Glacier Deep Archive | Cheapest, long-term archive | 12–48 hours |

**Trap:** "Most cost-effective for unknown access patterns?" — **S3 Intelligent-Tiering**, not Standard.
**Trap:** "Cheapest archival storage?" — **Glacier Deep Archive**, not Glacier Flexible Retrieval.

---

## 4. EC2 Pricing Models

| Model | Commitment | Discount | Interruption? |
|-------|-----------|----------|--------------|
| On-Demand | None | None | No |
| Reserved Instances | 1 or 3 years | Up to 72% | No |
| Spot Instances | None | Up to 90% | **Yes** — can be interrupted |
| Savings Plans | 1 or 3 years ($/hr commitment) | Up to 72% | No |
| Dedicated Hosts | Varies | Varies | No |

**Trap:** "Cheapest option for fault-tolerant batch jobs?" — **Spot Instances** (not On-Demand).
**Trap:** "Steady-state, predictable workload, best savings?" — **Reserved Instances** or **Savings Plans** (not Spot).
**Trap:** Spot Instances can be **interrupted** — never for databases or critical stateful apps.

---

## 5. Shared Responsibility Model Boundaries

| Responsibility | AWS | Customer |
|---------------|-----|----------|
| Physical data center security | ✅ | |
| Hardware and global infrastructure | ✅ | |
| Managed service patching (RDS, Lambda) | ✅ | |
| OS patching on EC2 | | ✅ |
| Data encryption | | ✅ |
| IAM user/role management | | ✅ |
| Security group configuration | | ✅ |
| S3 bucket policies | | ✅ |
| Network infrastructure (underlying) | ✅ | |
| VPC/subnet configuration | | ✅ |

**Trap:** "Who is responsible for patching the OS on an RDS instance?" — **AWS** (it's a managed service).
**Trap:** "Who is responsible for patching the OS on an EC2 instance?" — **Customer**.

---

## 6. Global vs Regional vs AZ-Scoped Services

| Scope | Services |
|-------|----------|
| **Global** | IAM, CloudFront, Route 53, WAF, Shield, S3 (namespace), Organizations |
| **Regional** | EC2 (launches in a Region/AZ), S3 (data stored in Region), Lambda, VPC, RDS |
| **AZ-Scoped** | EC2 instances, EBS volumes, Subnets |

**Trap:** "IAM users are created per Region" — **No**, IAM is **global**.
**Trap:** "EBS volumes can be attached to EC2 in another AZ" — **No**, same AZ only.

---

## 7. EBS vs EFS vs S3

| Feature | EBS | EFS | S3 |
|---------|-----|-----|-----|
| Type | Block storage | File storage (NFS) | Object storage |
| Attach to | One EC2 instance (usually) | Multiple EC2 instances | Accessible via API/HTTP |
| AZ scope | Single AZ | Multi-AZ | Regional (global namespace) |
| Use case | OS drive, databases | Shared file system | Static assets, backups, data lakes |

**Trap:** "Shared file storage across multiple EC2 instances" — **EFS**, not EBS.

---

## 8. RDS vs DynamoDB

| Feature | RDS | DynamoDB |
|---------|-----|----------|
| Type | Relational (SQL) | NoSQL (key-value/document) |
| Schema | Fixed schema | Flexible schema |
| Scaling | Vertical (instance resize) | Horizontal (automatic) |
| Management | Semi-managed (you choose instance) | Fully managed / serverless |
| Use case | Complex queries, transactions, joins | High-throughput, single-digit ms latency |

**Trap:** "Serverless database with automatic scaling?" — **DynamoDB**, not RDS.

---

## 9. Support Plans Confusion

| Feature | Basic | Developer | Business | Enterprise On-Ramp | Enterprise |
|---------|-------|-----------|----------|---------------------|------------|
| Trusted Advisor | 7 core checks | 7 core checks | **Full** | **Full** | **Full** |
| TAM | ❌ | ❌ | ❌ | Pool of TAMs | **Designated TAM** |
| Response time (critical) | N/A | N/A | 1 hour | 30 minutes | **15 minutes** |
| Price | Free | $29+/mo | $100+/mo | $5,500+/mo | $15,000+/mo |

**Trap:** "Which plan gives you a Technical Account Manager?" — **Enterprise** (designated) or Enterprise On-Ramp (pool). Not Business.
**Trap:** "Full Trusted Advisor checks?" — **Business** and above, not Developer.

---

## 10. SNS vs SQS vs EventBridge

| Service | Pattern | Delivery |
|---------|---------|----------|
| **SNS** | Pub/Sub | Push to multiple subscribers |
| **SQS** | Queue | Pull (consumers poll the queue) |
| **EventBridge** | Event bus | Rule-based routing to targets |

**Trap:** "Send a message to multiple subscribers simultaneously?" — **SNS**, not SQS.
**Trap:** "Decouple components with a message queue?" — **SQS**, not SNS.

---

## 11. Shield vs WAF vs GuardDuty vs Inspector

| Service | Protection Against |
|---------|--------------------|
| **Shield** | DDoS attacks (Standard = free, Advanced = paid) |
| **WAF** | Web exploits (SQL injection, XSS) — Layer 7 |
| **GuardDuty** | Threat detection using ML (analyzes logs) |
| **Inspector** | Vulnerability scanning of EC2/ECR/Lambda |

**Trap:** "Protect against SQL injection?" — **WAF**, not Shield.
**Trap:** "Automatic threat detection from VPC flow logs?" — **GuardDuty**, not Inspector.

---

## 12. AWS Organizations — Key Confusion

- **Service Control Policies (SCPs)** restrict what accounts CAN do — they don't grant permissions
- SCPs affect all users and roles in an account, **including the root user of that account**
- SCPs do NOT affect the management account
- **Consolidated billing** = one bill for all accounts, volume discounts
- **Organizational Units (OUs)** = grouping of accounts for policy application

**Trap:** "SCPs can grant permissions" — **No**, they only restrict.
