# Answer Key — All Practice Questions

> **Total Questions:** 155
> **Sources:** Domain-wise, Mixed Medium, Mixed Tough, Scenario-Based

---

## Quick Reference Table

| Q# | Domain | Answer | Summary |
|----|--------|--------|---------|
| Q1 | Cloud Concepts | C | Elasticity allows avoiding the need to predict infrastructure requirements |
| Q2 | Cloud Concepts | C | Increase speed and agility — deploy apps in minutes, go global fast |
| Q3 | Cloud Concepts | A, C, D | AWS CAF perspectives: Governance, Security, Operations |
| Q4 | Cloud Concepts | C | Performance Efficiency pillar — efficient use of computing resources |
| Q5 | Cloud Concepts | B | Pay-as-you-go pricing model — no upfront charges or long-term contracts |
| Q6 | Cloud Concepts | B | Rehost (lift and shift) — migrate with minimal changes |
| Q7 | Cloud Concepts | B | Economies of scale — aggregate usage results in lower prices |
| Q8 | Cloud Concepts | C | Design for failure — core AWS Well-Architected design principle |
| Q9 | Cloud Concepts | B | Agility — quickly provision/deprovision resources to innovate |
| Q10 | Cloud Concepts | C | Focus on business differentiators instead of infrastructure management |
| Q11 | Security and Compliance | B | Customer responsibility: patching OS on EC2 instances |
| Q12 | Security and Compliance | B | Security Hub — centralized view of security alerts across accounts |
| Q13 | Security and Compliance | B | SCPs — permission guardrails across AWS Organizations |
| Q14 | Security and Compliance | C | GuardDuty — threat detection using ML on VPC/CloudTrail/DNS logs |
| Q15 | Security and Compliance | B, D | Root account security: enable MFA + use IAM users for daily tasks |
| Q16 | Security and Compliance | C | Customer manages OS patches on EC2 (IaaS) |
| Q17 | Security and Compliance | B | Artifact — access to compliance reports (SOC, PCI, ISO) |
| Q18 | Security and Compliance | C | KMS — manages encryption keys for data at rest |
| Q19 | Security and Compliance | C | Explicit Deny always overrides any Allow in IAM |
| Q20 | Security and Compliance | B | Inspector — scans EC2, ECR, Lambda for vulnerabilities |
| Q21 | Cloud Technology and Services | C | Fargate — serverless containers without managing EC2 |
| Q22 | Cloud Technology and Services | B | Aurora — 5x MySQL performance, 6 copies across 3 AZs |
| Q23 | Cloud Technology and Services | C | Route 53 — managed DNS service (port 53) |
| Q24 | Cloud Technology and Services | C | EFS — shared file system across multiple EC2 instances and AZs |
| Q25 | Cloud Technology and Services | D | Snowball Edge — physical device for 80 TB data transfer |
| Q26 | Billing, Pricing, and Support | D | Enterprise Support plan provides a designated TAM |
| Q27 | Billing, Pricing, and Support | B | Budgets — alerts when costs exceed thresholds |
| Q28 | Billing, Pricing, and Support | C | Consolidated billing with Organizations — single bill + volume discounts |
| Q29 | Billing, Pricing, and Support | C | Pricing Calculator — estimate costs before using services |
| Q30 | Billing, Pricing, and Support | C | Business plan — minimum for full Trusted Advisor checks |
| Q31 | Cloud Technology and Services | C | Memory optimized (R family) for in-memory database workloads |
| Q32 | Cloud Technology and Services | C | Lambda — event-driven, short-duration, serverless compute |
| Q33 | Cloud Technology and Services | B | S3 Standard-IA — infrequent access with millisecond retrieval |
| Q34 | Cloud Technology and Services | B | S3 Lifecycle policies — automatic transitions between storage classes |
| Q35 | Cloud Technology and Services | B | EBS — persistent block storage for EC2 instances |
| Q36 | Cloud Technology and Services | B | RDS Read Replicas — offload read queries from primary database |
| Q37 | Cloud Technology and Services | B | DynamoDB — serverless NoSQL with single-digit ms latency |
| Q38 | Cloud Technology and Services | B | Aurora — auto-scaling storage up to 128 TB, 15 replicas |
| Q39 | Cloud Technology and Services | B | Internet Gateway — enables public subnet internet communication |
| Q40 | Cloud Technology and Services | B | NAT Gateway — outbound internet for private subnet instances |
| Q41 | Cloud Technology and Services | B | Security Groups (stateful, instance) vs NACLs (stateless, subnet) |
| Q42 | Cloud Technology and Services | B | CloudFront — CDN caching at edge locations for low latency |
| Q43 | Cloud Technology and Services | C | Latency-based routing — Route 53 routes to lowest latency Region |
| Q44 | Cloud Technology and Services | B | ALB — Layer 7 load balancer with path-based routing |
| Q45 | Cloud Technology and Services | B | ECS — Docker container orchestration with AWS integration |
| Q46 | Cloud Technology and Services | B | EKS — managed Kubernetes service for existing K8s workloads |
| Q47 | Cloud Technology and Services | B | CloudFormation — Infrastructure as Code using JSON/YAML |
| Q48 | Cloud Technology and Services | B | EC2 Auto Scaling — add/remove instances based on metrics |
| Q49 | Cloud Technology and Services | B | SNS — pub/sub messaging to multiple subscribers simultaneously |
| Q50 | Cloud Technology and Services | B | SQS — message queue for decoupling and async processing |
| Q51 | Cloud Technology and Services | C | Snowmobile — exabyte-scale transfer for 50 PB of data |
| Q52 | Cloud Technology and Services | B | CloudTrail — records who/what/when for API calls |
| Q53 | Cloud Technology and Services | C | Config — tracks resource configurations and compliance rules |
| Q54 | Cloud Technology and Services | B | Direct Connect — dedicated private connection to AWS |
| Q55 | Cloud Technology and Services | B | ELB + Auto Scaling — traffic distribution + capacity management |
| Q56 | Security and Compliance | C | AWS manages OS/runtime patching for Lambda (serverless) |
| Q57 | Security and Compliance | B | Explicit Deny in group policy overrides user's Allow |
| Q58 | Security and Compliance | B | SCP restricts maximum permissions — IAM cannot exceed SCP |
| Q59 | Security and Compliance | B | WAF — protects against SQL injection and XSS |
| Q60 | Security and Compliance | C | Shield Advanced + WAF — DDoS protection + 24/7 response team |
| Q61 | Security and Compliance | B | Macie — discovers sensitive data (PII) in S3 using ML |
| Q62 | Security and Compliance | C | KMS with CMK — customer-controlled encryption keys with audit |
| Q63 | Security and Compliance | B | Control Tower — automated multi-account governance with guardrails |
| Q64 | Security and Compliance | B | Preventive guardrails (SCPs) vs Detective guardrails (Config rules) |
| Q65 | Security and Compliance | C | Security Hub — aggregated security dashboard + compliance checks |
| Q66 | Security and Compliance | B | Artifact — download SOC 2 and ISO 27001 compliance reports |
| Q67 | Security and Compliance | B, D | Root-only actions: close account, change support plan |
| Q68 | Security and Compliance | C | MFA — adds second authentication factor beyond password |
| Q69 | Security and Compliance | B | Security Groups are stateful — return traffic auto-allowed |
| Q70 | Security and Compliance | B | NACL rules evaluated in numerical order — first match wins |
| Q71 | Security and Compliance | B | Trusted Advisor — security best practice checks |
| Q72 | Security and Compliance | B | CloudTrail — investigate who/when/where for security incidents |
| Q73 | Security and Compliance | B | Customer responsible for S3 bucket policies and access controls |
| Q74 | Security and Compliance | C | SCP with aws:RequestedRegion to restrict deployments to specific Regions |
| Q75 | Security and Compliance | C | SSE-S3 — S3 default encryption since January 2023 |
| Q76 | Cloud Concepts | B | Security pillar — protect data, systems, and assets |
| Q77 | Cloud Concepts | C | Sustainability — newest (6th) pillar of Well-Architected Framework |
| Q78 | Cloud Concepts | B | CAF People perspective — training, skills, org change management |
| Q79 | Cloud Concepts | A, C, D | Six advantages: speed/agility, trade fixed for variable, economies of scale |
| Q80 | Cloud Concepts | C | Repurchase — switch to SaaS (e.g., on-prem CRM to Salesforce) |
| Q81 | Cloud Concepts | B | Retire — decommission unused legacy applications |
| Q82 | Cloud Concepts | B | Total Cost of Ownership (TCO) — full cost comparison on-prem vs cloud |
| Q83 | Cloud Concepts | B | CapEx (upfront hardware) vs OpEx (pay-as-you-go cloud) |
| Q84 | Cloud Concepts | C | Hybrid cloud — cloud + on-premises for regulatory requirements |
| Q85 | Cloud Concepts | B | Elasticity (auto, real-time) vs Scalability (ability to grow) |
| Q86 | Cloud Concepts | B | High availability (minimal downtime) vs Fault tolerance (zero downtime) |
| Q87 | Cloud Concepts | B | AWS Region — geographic area with 2+ Availability Zones |
| Q88 | Cloud Concepts | B | Multi-AZ deployment — minimum to survive a single data center failure |
| Q89 | Cloud Concepts | C | Reliability pillar — consistent, correct performance + failure recovery |
| Q90 | Cloud Concepts | C | Refactor/Re-architect — monolith to microservices for cloud-native |
| Q91 | Billing, Pricing, and Support | C | Reserved Instances / Savings Plans for steady-state 24/7 workloads |
| Q92 | Billing, Pricing, and Support | C | Spot Instances — up to 90% discount for fault-tolerant batch jobs |
| Q93 | Billing, Pricing, and Support | A, E | Free Tier: 750 hrs EC2 t2/t3.micro (12-mo) + 1M Lambda requests (always free) |
| Q94 | Billing, Pricing, and Support | B | EC2 Savings Plans (locked family/Region) vs Compute Savings Plans (flexible) |
| Q95 | Billing, Pricing, and Support | C | Business plan — 24/7 phone/chat/email with Cloud Support Engineers |
| Q96 | Billing, Pricing, and Support | D | Enterprise — <15 min response for business-critical system down |
| Q97 | Billing, Pricing, and Support | C | Core Trusted Advisor checks (Security + Service Limits) for all plans |
| Q98 | Billing, Pricing, and Support | B | Cost Explorer — visualize/analyze spending patterns + forecast |
| Q99 | Billing, Pricing, and Support | B | Unused RI discounts shared across accounts via consolidated billing |
| Q100 | Billing, Pricing, and Support | B | Cost allocation tags — categorize costs by department/project |
| Q101 | Billing, Pricing, and Support | C | Data transfer IN = free; Data transfer OUT = charged after free tier |
| Q102 | Billing, Pricing, and Support | C | TAM — proactive guidance, exclusive to Enterprise Support |
| Q103 | Billing, Pricing, and Support | B | On-Demand + stop/start — best for partial-day dev/test workloads |
| Q104 | Billing, Pricing, and Support | C | Cost and Usage Report (CUR) — most granular line-item billing data |
| Q105 | Billing, Pricing, and Support | B | Business plan — 24/7 support + full Trusted Advisor + <1 hr response, no TAM needed |
| Q106 | Cloud Technology and Services | C | Fargate — serverless containers without managing servers/clusters |
| Q107 | Security and Compliance | C | Customer responsibility: configuring security group rules |
| Q108 | Billing, Pricing, and Support | B | On-Demand — pay by hour/second with no commitment |
| Q109 | Cloud Concepts | C | Elastic Beanstalk — PaaS for quick deployment with auto-scaling |
| Q110 | Cloud Technology and Services | B | RDS — managed relational DB supporting MySQL, PostgreSQL, Oracle, etc. |
| Q111 | Security and Compliance | C | KMS — manages encryption keys for S3 and other services |
| Q112 | Billing, Pricing, and Support | B | Pricing Calculator — compare on-prem vs cloud costs |
| Q113 | Cloud Technology and Services | B | CloudFront — CDN caching at edge locations |
| Q114 | Security and Compliance | B | GuardDuty — continuous threat monitoring using ML |
| Q115 | Cloud Concepts | C | IaaS — highest flexibility and management control |
| Q116 | Cloud Technology and Services | B | Glue — managed ETL service for data pipelines |
| Q117 | Security and Compliance | B | Artifact — compliance reports (SOC, PCI) |
| Q118 | Billing, Pricing, and Support | C | Business plan — minimum for 24/7 phone/chat/email support |
| Q119 | Cloud Technology and Services | C | Lightsail — simple VPS for websites at predictable pricing |
| Q120 | Cloud Concepts | C | Fault tolerance — system remains operational despite component failures |
| Q121 | Cloud Technology and Services | B | VPC — isolated virtual network within AWS Cloud |
| Q122 | Security and Compliance | B | Customer responsibility: enforcing MFA for IAM users |
| Q123 | Billing, Pricing, and Support | C | Consolidated Billing — single invoice for multiple accounts |
| Q124 | Cloud Technology and Services | C | ELB — distributes incoming traffic across multiple targets |
| Q125 | Cloud Concepts | B | Trade fixed expense for variable expense — stop paying for data centers |
| Q126 | Cloud Technology and Services | C | DynamoDB — key-value NoSQL with millions of requests/sec |
| Q127 | Security and Compliance | A, C | Customer: EC2 OS patching + S3 data encryption |
| Q128 | Billing, Pricing, and Support | C | Standard RI 3-year All Upfront — greatest savings for uninterrupted workloads |
| Q129 | Cloud Concepts | A, B, D | Well-Architected pillars: Sustainability, Cost Optimization, Reliability |
| Q130 | Cloud Technology and Services | C | Athena — query S3 data with SQL, no infrastructure to manage |
| Q131 | Security and Compliance | B, C | Exposed keys: deactivate/rotate + review CloudTrail logs |
| Q132 | Billing, Pricing, and Support | B | Organizations with Consolidated Billing — share RI discounts + single bill |
| Q133 | Cloud Technology and Services | C | Snowball Edge — physical transfer for 80 TB with limited bandwidth |
| Q134 | Security and Compliance | C | WAF — protects web apps from SQL injection and XSS |
| Q135 | Cloud Concepts | B | Well-Architected Tool — review architecture against best practices |
| Q136 | Cloud Technology and Services | A, C | SQS (queues) + SNS (pub/sub) for decoupling components |
| Q137 | Billing, Pricing, and Support | C | Spot Instances — cheapest for interruptible batch processing |
| Q138 | Cloud Technology and Services | B | CloudTrail — API call logging for governance and auditing |
| Q139 | Security and Compliance | C | SCPs — restrict EC2 launches to approved regions in Organizations |
| Q140 | Cloud Concepts | C | Microservices — small, independent services communicating via APIs |
| Q141 | Cloud Technology and Services | C | RI baseline + Auto Scaling On-Demand for holiday traffic spikes |
| Q142 | Security and Compliance | A, B | Artifact (HIPAA/BAA docs) + Trusted Advisor (S3 public access check) |
| Q143 | Cloud Technology and Services | C | S3 → SQS → Auto Scaling EC2 for long video processing (>15 min) |
| Q144 | Billing, Pricing, and Support | C | Organizations Consolidated Billing — single invoice + volume discounts for 15 depts |
| Q145 | Cloud Technology and Services | B | Direct Connect (primary) + VPN (backup) for low-latency private connection |
| Q146 | Cloud Concepts | B | CI/CD — automated testing and deployment for frequent releases |
| Q147 | Security and Compliance | B | WAF + Shield Advanced — Layer 7 attacks + DDoS protection |
| Q148 | Cloud Technology and Services | A, C | SNS (push notifications) + SES (email delivery) |
| Q149 | Cloud Technology and Services | A, C | AWS Regions (data residency) + Dedicated Hosts (hardware isolation) |
| Q150 | Billing, Pricing, and Support | C | Trusted Advisor — automated checks across 5 categories |
| Q151 | Cloud Technology and Services | A | Rehost EC2 + RDS SQL Server — minimal changes for legacy Windows app |
| Q152 | Security and Compliance | B | Cognito — user authentication and role-based access for apps |
| Q153 | Cloud Technology and Services | B | Kinesis Data Streams — real-time ingestion at 500K events/sec |
| Q154 | Cloud Concepts | B | Pilot Light DR — idle DR site with rapid scale-up capability |
| Q155 | Billing, Pricing, and Support | B | Spot Instances — ML training with checkpointing for max savings |

---

## Question Distribution Summary

| Range | Source File | Domain | Count |
|-------|-----------|--------|-------|
| Q1–Q10 | domain-1-cloud-concepts.md | Cloud Concepts | 10 |
| Q11–Q20 | domain-2-security-and-compliance.md | Security and Compliance | 10 |
| Q21–Q25 | domain-3-cloud-technology-and-services.md | Cloud Technology and Services | 5 |
| Q26–Q30 | domain-4-billing-pricing-and-support.md | Billing, Pricing, and Support | 5 |
| Q31–Q55 | domain-3-cloud-technology-and-services.md | Cloud Technology and Services | 25 |
| Q56–Q75 | domain-2-security-and-compliance.md | Security and Compliance | 20 |
| Q76–Q90 | domain-1-cloud-concepts.md | Cloud Concepts | 15 |
| Q91–Q105 | domain-4-billing-pricing-and-support.md | Billing, Pricing, and Support | 15 |
| Q106–Q125 | mixed-medium.md | Mixed (Medium Difficulty) | 20 |
| Q126–Q140 | mixed-tough.md | Mixed (Tough Difficulty) | 15 |
| Q141–Q155 | scenario-based.md | Scenario-Based (Mixed Domains) | 15 |

---

## Domain Totals

| Domain | Total Questions |
|--------|----------------|
| Cloud Concepts | ~35 |
| Security and Compliance | ~40 |
| Cloud Technology and Services | ~50 |
| Billing, Pricing, and Support | ~30 |
| **Total** | **155** |

---
