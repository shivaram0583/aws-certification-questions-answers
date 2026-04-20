# Shared Responsibility Model Cheatsheet

> Quick reference for the AWS Shared Responsibility Model — one of the most tested topics on CLF-C02.

---

## The Core Principle

> **AWS is responsible for security OF the cloud.**
> **The customer is responsible for security IN the cloud.**

---

## Visual Summary

```
┌─────────────────────────────────────────────────────┐
│                CUSTOMER RESPONSIBILITY               │
│          "Security IN the Cloud"                     │
│                                                       │
│  • Customer data                                      │
│  • Platform, applications, IAM                        │
│  • Operating system, network, firewall config (EC2)   │
│  • Client-side data encryption                        │
│  • Server-side encryption (file system and/or data)   │
│  • Network traffic protection (encryption/integrity)  │
├─────────────────────────────────────────────────────┤
│                 AWS RESPONSIBILITY                     │
│          "Security OF the Cloud"                      │
│                                                       │
│  • Hardware / AWS global infrastructure               │
│  • Regions, Availability Zones, Edge Locations        │
│  • Compute, Storage, Database, Networking (physical)  │
│  • Managed service infrastructure                     │
│  • Hypervisor                                         │
│  • Physical security of data centers                  │
└─────────────────────────────────────────────────────┘
```

---

## Responsibility by Service Type

### IaaS (e.g., Amazon EC2)

| Component | Responsible Party |
|-----------|------------------|
| Physical hardware | AWS |
| Hypervisor | AWS |
| Networking infrastructure | AWS |
| Guest operating system | **Customer** |
| OS patching and updates | **Customer** |
| Application software | **Customer** |
| Security group configuration | **Customer** |
| Data encryption | **Customer** |
| IAM management | **Customer** |

### Managed Services (e.g., Amazon RDS)

| Component | Responsible Party |
|-----------|------------------|
| Physical hardware | AWS |
| Operating system | **AWS** |
| Database engine patching | **AWS** |
| High availability (Multi-AZ) | **AWS** (provisioned by customer) |
| Database user accounts | **Customer** |
| Data in the database | **Customer** |
| Security group configuration | **Customer** |
| Encryption settings | **Customer** |

### Serverless (e.g., AWS Lambda, DynamoDB)

| Component | Responsible Party |
|-----------|------------------|
| Physical hardware | AWS |
| Operating system | AWS |
| Runtime patching | AWS |
| Scaling | AWS |
| Function code / data | **Customer** |
| IAM permissions | **Customer** |
| Data encryption | **Customer** |

---

## Shared Controls

Some controls are shared between AWS and the customer:

| Control | AWS Side | Customer Side |
|---------|----------|---------------|
| **Patch management** | Infrastructure patching | Guest OS and app patching |
| **Configuration management** | Infrastructure device config | Application and DB config |
| **Awareness & training** | AWS employee training | Customer employee training |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| "Who patches the OS on EC2?" | **Customer** |
| "Who patches the OS on RDS?" | **AWS** |
| "Who is responsible for data encryption?" | **Customer** |
| "Who secures the physical data center?" | **AWS** |
| "Who configures security groups?" | **Customer** |
| "Who manages the hypervisor?" | **AWS** |
| "Who is responsible for IAM policies?" | **Customer** |
| "Who patches Lambda runtime?" | **AWS** |
| "Who manages firewall rules on EC2?" | **Customer** |
| "Who is responsible for VPC/subnet configuration?" | **Customer** |
| "Who manages the underlying network infrastructure?" | **AWS** |
| "Who ensures physical hardware disposal meets compliance?" | **AWS** |
| "Who manages S3 bucket access policies?" | **Customer** |

---

## Easy Decision Rule

1. **Is it physical infrastructure?** → AWS
2. **Is it data or content?** → Customer
3. **Is it configuration of a service?** → Customer
4. **Is it the underlying platform of a managed service?** → AWS
5. **Is it access management (who can do what)?** → Customer
