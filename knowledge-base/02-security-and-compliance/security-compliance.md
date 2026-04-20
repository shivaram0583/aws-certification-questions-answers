# Domain 2: Security and Compliance — Revision Notes

---

## Shared Responsibility Model

### The Core Rule
- **AWS** = Security **OF** the cloud (hardware, software, networking, facilities)
- **Customer** = Security **IN** the cloud (data, configuration, access)

### Responsibility Breakdown by Service Type

| Responsibility | IaaS (EC2) | PaaS (RDS) | Serverless (Lambda, S3) |
|---------------|-----------|-----------|------------------------|
| Data | Customer | Customer | Customer |
| Application code | Customer | Customer | Customer |
| IAM / access control | Customer | Customer | Customer |
| OS patching | Customer | **AWS** | **AWS** |
| Network/firewall config | Customer | Customer (SG) | **AWS** (mostly) |
| Encryption config | Customer | Customer | Customer |
| Infrastructure | **AWS** | **AWS** | **AWS** |
| Physical security | **AWS** | **AWS** | **AWS** |

### Always Customer Responsibility
- Data classification and encryption decisions
- IAM user/role management
- MFA on accounts
- Security group/NACL rules
- Application-level security

### Always AWS Responsibility
- Physical data center security
- Hardware decommissioning
- Hypervisor patching
- Network infrastructure
- Edge locations and global infrastructure

---

## IAM — Identity and Access Management

### Core Components

| Component | Description |
|-----------|------------|
| **Users** | Individual identities for people/applications |
| **Groups** | Collections of users sharing permissions |
| **Roles** | Temporary credentials for AWS services or cross-account access |
| **Policies** | JSON documents defining Allow/Deny permissions |

### Key Principles
- **Root Account:** Has full access — secure with MFA, do NOT use for daily tasks
- **Least Privilege:** Grant only the permissions required to perform a task
- **IAM is global** — not tied to any Region
- Users have NO permissions by default
- Policies can be **identity-based** (attached to users/groups/roles) or **resource-based** (attached to resources)
- **Inline policies** = attached to a single entity; **Managed policies** = reusable, can attach to multiple entities

### MFA Options
- Virtual MFA device (Authenticator app)
- Hardware TOTP token
- FIDO2 security key
- MFA for root account is **critical**

### IAM Best Practices
- Enable MFA for all users, especially root
- Create individual users, don't share credentials
- Use groups to assign permissions
- Use roles for applications and services (never embed access keys)
- Rotate credentials regularly
- Use IAM Access Analyzer to review permissions

---

## AWS Security Services Overview

| Service | Purpose | Key Points |
|---------|---------|------------|
| **AWS Shield** | DDoS protection | Standard (free, automatic) + Advanced (paid, 24/7 DRT, cost protection) |
| **AWS WAF** | Web Application Firewall | Protects against SQL injection, XSS; works with CloudFront, ALB, API Gateway |
| **Amazon GuardDuty** | Threat detection | ML-based, analyzes CloudTrail, VPC Flow Logs, DNS logs; no agent needed |
| **Amazon Inspector** | Vulnerability assessment | Automated scanning of EC2, Lambda, ECR for software vulnerabilities |
| **Amazon Macie** | Data security | Uses ML to discover and protect sensitive data (PII) in S3 |
| **AWS Security Hub** | Centralized security view | Aggregates findings from GuardDuty, Inspector, Macie, Firewall Manager |
| **AWS KMS** | Key management | Create and manage encryption keys; integrated with most AWS services |
| **AWS CloudTrail** | API activity logging | Records all API calls (who, what, when, where); governance and compliance |
| **AWS Artifact** | Compliance documents | Self-service portal for AWS compliance reports and agreements (SOC, PCI, etc.) |

### Quick Differentiators
- **Shield** = DDoS → **WAF** = Layer 7 (HTTP) attacks → **GuardDuty** = Intelligent threat detection
- **Inspector** = vulnerability scanning → **Macie** = sensitive data in S3
- **Security Hub** = single pane of glass for all security findings
- **CloudTrail** = "who did what" → **CloudWatch** = "how is it performing"

---

## AWS Compliance Programs

| Program | Description |
|---------|------------|
| **SOC 1/2/3** | Service Organization Controls (audit reports) |
| **PCI DSS** | Payment Card Industry Data Security Standard |
| **HIPAA** | Health Insurance Portability and Accountability Act |
| **FedRAMP** | US Federal government compliance |
| **GDPR** | EU data protection regulation |
| **ISO 27001** | Information security management standard |

- **AWS Artifact** provides access to compliance reports and agreements
- **AWS Compliance Program** page lists all certifications
- AWS is compliant, but customer must **configure** their environment to be compliant (shared responsibility)

---

## VPC Security — Security Groups vs NACLs

| Feature | Security Groups (SG) | Network ACLs (NACL) |
|---------|---------------------|---------------------|
| **Level** | Instance level | Subnet level |
| **State** | **Stateful** (return traffic auto-allowed) | **Stateless** (must explicitly allow return traffic) |
| **Rules** | Allow rules only | Allow AND Deny rules |
| **Default** | Denies all inbound, allows all outbound | Allows all inbound and outbound |
| **Evaluation** | All rules evaluated together | Rules evaluated in order (lowest number first) |
| **Association** | Assigned to ENI/instance | Assigned to subnet |

> **Exam Tip:** "Stateful" = Security Groups. "Stateless" = NACLs. If a question mentions "deny a specific IP," the answer is NACL (SGs can only allow).

---

## Encryption

### At Rest vs In Transit

| Type | What | How |
|------|------|-----|
| **At Rest** | Data stored on disk/storage | KMS keys, SSE-S3, SSE-KMS, SSE-C |
| **In Transit** | Data moving across the network | TLS/SSL, HTTPS, VPN, ACM certificates |

### Key Encryption Services

| Service | Purpose |
|---------|---------|
| **AWS KMS** | Create, manage, rotate encryption keys; integrated with 100+ services |
| **AWS ACM** (Certificate Manager) | Provision, manage, deploy SSL/TLS certificates for HTTPS |
| **AWS Secrets Manager** | Store, rotate, retrieve database credentials, API keys, secrets |
| **AWS CloudHSM** | Dedicated hardware security module; you manage your own keys |

### Quick Differentiators
- **KMS** = managed key service (most common answer on exam)
- **CloudHSM** = dedicated hardware, full control (regulatory/compliance needs)
- **ACM** = SSL/TLS certificates only
- **Secrets Manager** = rotate secrets automatically (RDS passwords, API keys)

---

## AWS Organizations & SCPs

### AWS Organizations
- Centrally manage multiple AWS accounts
- **Consolidated billing** — single payment method, volume discounts
- **Organizational Units (OUs)** — group accounts hierarchically
- **Service Control Policies (SCPs)** — set permission guardrails across accounts

### SCPs Key Points
- SCPs do NOT grant permissions — they **restrict** what is allowed
- Applied to OUs or accounts (not individual IAM users)
- The root account in a member account IS affected by SCPs
- SCPs don't affect the management account
- IAM policies AND SCPs must both allow an action for it to be permitted

---

## AWS Control Tower & Guardrails

### Control Tower
- Automates setup of a secure, multi-account AWS environment (landing zone)
- Built on top of AWS Organizations
- Provides a dashboard to manage governance

### Guardrails (Controls)

| Type | Description | Example |
|------|------------|---------|
| **Preventive** | Disallow actions (uses SCPs) | Disallow deletion of CloudTrail logs |
| **Detective** | Detect noncompliance (uses AWS Config rules) | Detect whether MFA is enabled for root |
| **Proactive** | Check resources before provisioning (uses CloudFormation hooks) | Ensure RDS instances are encrypted |

### Guardrail Behavior

| Behavior | Description |
|----------|------------|
| **Mandatory** | Always enforced by Control Tower |
| **Strongly recommended** | Based on AWS best practices |
| **Elective** | Optional, commonly used for enterprise governance |

---

## Exam Tips Summary

- Shared responsibility: if the question is about **patching guest OS**, it's the customer (EC2). If it's about **patching infrastructure**, it's AWS
- **Root account** = do not use daily, enable MFA, use for billing tasks only
- **GuardDuty** = "intelligent threat detection" / "anomaly detection"
- **Inspector** = "vulnerability scanning" / "CVE"
- **Macie** = "PII" / "sensitive data in S3"
- **Shield Advanced** = DDoS cost protection + 24/7 DRT
- **WAF** = "SQL injection" / "XSS" / "Layer 7"
- **CloudTrail** = audit/compliance; **Config** = compliance over time; **CloudWatch** = monitoring/metrics
- **KMS** is the default answer for encryption questions unless they mention "dedicated hardware" (CloudHSM)
- NACLs are the only way to **deny** specific traffic in a VPC
