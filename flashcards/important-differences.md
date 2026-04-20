# Important Differences — Flashcards

> Key distinctions between commonly confused services and concepts.

---

## CloudTrail vs CloudWatch
| CloudTrail | CloudWatch |
|-----------|------------|
| WHO did what (API audit log) | HOW is the system performing (metrics) |
| Records API calls | Collects metrics, logs, alarms |
| "Who deleted that instance?" | "What's the CPU usage?" |

---

## Security Groups vs NACLs
| Security Group | NACL |
|---------------|------|
| Instance level | Subnet level |
| Stateful | Stateless |
| Allow rules only | Allow AND deny rules |
| All rules evaluated together | Rules evaluated in order |

---

## EBS vs EFS vs S3
| EBS | EFS | S3 |
|-----|-----|-----|
| Block storage | File storage (NFS) | Object storage |
| Attached to 1 EC2 | Shared across many EC2 | Accessed via API |
| Single AZ | Multi-AZ | Regional |
| OS disk, databases | Shared files | Static assets, backups |

---

## RDS vs DynamoDB
| RDS | DynamoDB |
|-----|----------|
| Relational (SQL) | NoSQL (key-value) |
| Fixed schema | Flexible schema |
| You choose instance type | Serverless |
| Complex queries, joins | Simple lookups, high throughput |

---

## Reserved Instances vs Spot Instances
| Reserved | Spot |
|----------|------|
| 1–3 year commitment | No commitment |
| Up to 72% discount | Up to 90% discount |
| Cannot be interrupted | CAN be interrupted |
| Steady-state workloads | Fault-tolerant, flexible workloads |

---

## Shield vs WAF
| Shield | WAF |
|--------|-----|
| DDoS protection | Web exploit protection |
| Layer 3/4 (Standard); Layer 7 (Advanced) | Layer 7 only |
| Standard = free | Pay per rule + request |
| SYN floods, UDP reflection | SQL injection, XSS |

---

## GuardDuty vs Inspector
| GuardDuty | Inspector |
|-----------|-----------|
| Threat detection (ML on logs) | Vulnerability scanning |
| Analyzes CloudTrail, VPC Flow Logs, DNS | Scans EC2, ECR, Lambda |
| "Is someone crypto mining?" | "Is this software vulnerable?" |

---

## SNS vs SQS
| SNS | SQS |
|-----|-----|
| Pub/Sub (push) | Queue (pull) |
| Multiple subscribers | Single consumer group |
| Notifications | Decoupling components |
| No persistence | Up to 14 days retention |

---

## On-Demand vs Reserved vs Savings Plans
| On-Demand | Reserved | Savings Plans |
|-----------|----------|---------------|
| No commitment | Specific instance type + Region | $/hr commitment |
| Highest cost | Up to 72% off | Up to 72% off |
| Full flexibility | Less flexible | More flexible than Reserved |

---

## Multi-AZ vs Read Replicas (RDS)
| Multi-AZ | Read Replicas |
|----------|---------------|
| High availability | Read performance |
| Automatic failover | No auto-failover |
| Same Region only | Can be cross-Region |
| Synchronous replication | Asynchronous replication |
| Cannot read from standby | Can read from replicas |

---

## CapEx vs OpEx
| CapEx | OpEx |
|-------|------|
| Capital Expenditure | Operational Expenditure |
| Large upfront investment | Pay-as-you-go |
| Own physical hardware | Rent compute capacity |
| On-premises model | Cloud model |

---

## Organizations SCPs vs IAM Policies
| SCPs | IAM Policies |
|------|-------------|
| Restrict what accounts CAN do | Grant/deny permissions |
| Apply to entire accounts/OUs | Apply to users/groups/roles |
| Don't grant permissions | Can grant permissions |
| Affect root user of member accounts | Don't affect root user |

---

## CloudFormation vs Elastic Beanstalk
| CloudFormation | Elastic Beanstalk |
|---------------|-------------------|
| Infrastructure as Code | Platform as a Service |
| Define ANY AWS resource | Deploy web applications |
| JSON/YAML templates | Upload code, AWS handles rest |
| Full control | Simplified deployment |

---

## Direct Connect vs VPN
| Direct Connect | VPN |
|---------------|-----|
| Dedicated physical connection | Encrypted over internet |
| Consistent latency | Variable latency |
| Higher bandwidth | Lower bandwidth |
| Takes weeks to set up | Quick to set up |
| More expensive | Less expensive |

---

## Artifact vs Trusted Advisor
| Artifact | Trusted Advisor |
|----------|-----------------|
| Compliance reports (SOC, PCI) | Best practice recommendations |
| Download audit documents | Check cost, security, performance |
| For compliance teams | For optimization |

---

## Cost Explorer vs Budgets vs Pricing Calculator
| Cost Explorer | Budgets | Pricing Calculator |
|--------------|---------|-------------------|
| Analyze PAST spending | Set FUTURE alerts | Estimate BEFORE using |
| Graphs and reports | Notifications | What-if scenarios |
| "What did I spend?" | "Alert me at $X" | "What will it cost?" |
