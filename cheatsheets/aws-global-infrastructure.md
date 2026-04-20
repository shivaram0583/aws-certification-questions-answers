# AWS Global Infrastructure Cheatsheet

> Regions, Availability Zones, Edge Locations, and global services for CLF-C02.

---

## Core Components

### Regions
- **What:** A geographic area containing multiple data centers
- **Count:** 30+ Regions worldwide (and growing)
- **Naming:** e.g., us-east-1 (N. Virginia), eu-west-1 (Ireland), ap-southeast-1 (Singapore)
- **Independence:** Each Region is completely independent and isolated from other Regions
- **Most services are Regional** — data does not automatically replicate across Regions

### How to Choose a Region
| Factor | Consideration |
|--------|--------------|
| **Compliance** | Data residency requirements (e.g., data must stay in EU) |
| **Latency** | Choose the Region closest to your users |
| **Service availability** | Not all services are available in every Region |
| **Pricing** | Costs vary by Region (US East is often cheapest) |

### Availability Zones (AZs)
- **What:** One or more discrete data centers within a Region
- **Count:** 90+ AZs globally
- **Minimum:** Every Region has at least **2 AZs** (most have 3+)
- **Separation:** Physically separated from each other (different buildings, power, networking)
- **Connection:** Connected via low-latency, high-bandwidth, redundant networking
- **Purpose:** Enables high availability and fault tolerance within a Region
- **Naming:** e.g., us-east-1a, us-east-1b, us-east-1c

### Edge Locations
- **What:** Data centers used by CloudFront (CDN) and Route 53 (DNS) to cache content closer to users
- **Count:** 400+ Edge Locations + Regional Edge Caches
- **Purpose:** Reduce latency for end users globally
- **Services using them:** CloudFront, Route 53, Lambda@Edge, AWS Global Accelerator, WAF

### Local Zones
- **What:** Extensions of a Region closer to end users for latency-sensitive applications
- **Use case:** Real-time gaming, media streaming, AR/VR
- **Difference from AZ:** Closer to population centers, not part of the main Region AZs

### Wavelength Zones
- **What:** AWS infrastructure deployed within telecom carrier data centers
- **Use case:** Ultra-low latency applications for 5G devices

### AWS Outposts
- **What:** AWS-managed infrastructure installed in your own on-premises data center
- **Use case:** Hybrid cloud, data residency, low-latency local processing

---

## Global vs Regional vs AZ-Scoped Services

### Global Services (Not tied to a specific Region)
| Service | Notes |
|---------|-------|
| IAM | Users, roles, policies are global |
| Route 53 | DNS is global |
| CloudFront | CDN is global (uses edge locations) |
| WAF | Can be global (with CloudFront) or regional |
| AWS Shield | Global DDoS protection |
| AWS Organizations | Multi-account management |
| S3 | Bucket namespace is global, but data is stored in a chosen Region |

### Regional Services (Operate within a specific Region)
| Service | Notes |
|---------|-------|
| EC2 | Instances run in a specific AZ within a Region |
| Lambda | Functions are deployed in a Region |
| RDS | Database instances in a Region |
| VPC | Networks are Regional |
| S3 (data) | Objects stored in a Region |
| DynamoDB | Tables in a Region (Global Tables for multi-Region) |
| ELB | Load balancers operate within a Region |

### AZ-Scoped Resources
| Resource | Notes |
|----------|-------|
| EC2 instances | Run in a specific AZ |
| EBS volumes | Exist in a specific AZ (can't attach cross-AZ) |
| Subnets | Each subnet is in a single AZ |
| RDS (single-AZ) | Database in one AZ |

---

## Key Numbers to Remember

| Fact | Value |
|------|-------|
| AWS Regions | 30+ |
| Availability Zones | 90+ |
| Edge Locations | 400+ |
| Minimum AZs per Region | 2 |
| Countries with Regions | 20+ |

---

## Multi-AZ vs Multi-Region

| Strategy | Benefit | Use Case |
|----------|---------|----------|
| **Multi-AZ** | High availability within a Region | Standard HA (RDS Multi-AZ, ELB across AZs) |
| **Multi-Region** | Disaster recovery + global reach | Business continuity, global applications |

---

## Common Exam Questions

| Question | Answer |
|----------|--------|
| "What provides high availability within a Region?" | Multiple Availability Zones |
| "What reduces latency for global users?" | Edge Locations (CloudFront) |
| "What determines where your data is stored?" | Region selection |
| "Can EBS volumes span AZs?" | No — single AZ only |
| "Is IAM regional or global?" | Global |
| "How many AZs does a Region have at minimum?" | 2 |
