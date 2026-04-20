# AWS Support Plans Cheatsheet

> Comparison of all AWS Support plans for CLF-C02.

---

## Support Plans Overview

| Feature | Basic | Developer | Business | Enterprise On-Ramp | Enterprise |
|---------|-------|-----------|----------|---------------------|------------|
| **Price** | Free | $29/mo or 3% of usage | $100/mo or 10% of usage | $5,500/mo | $15,000/mo |
| **Use case** | Experimenting | Development/testing | Production workloads | Business-critical | Mission-critical |
| **Technical support** | None | 1 contact, email only | Unlimited contacts, phone/email/chat | Unlimited contacts, phone/email/chat | Unlimited contacts, phone/email/chat |
| **Trusted Advisor** | 7 core checks | 7 core checks | **Full checks** | **Full checks** | **Full checks** |
| **TAM** | ❌ | ❌ | ❌ | **Pool of TAMs** | **Designated TAM** |
| **Concierge Support** | ❌ | ❌ | ❌ | ❌ | ✅ |
| **Infrastructure Event Management** | ❌ | ❌ | Extra fee | ✅ (1/year) | ✅ |
| **Training** | Self-paced labs | Self-paced labs | Self-paced labs | Self-paced labs | Self-paced labs + online training |

---

## Response Times

| Severity | Basic | Developer | Business | Enterprise On-Ramp | Enterprise |
|----------|-------|-----------|----------|---------------------|------------|
| General guidance | N/A | 24 business hours | 24 hours | 24 hours | 24 hours |
| System impaired | N/A | 12 business hours | 12 hours | 12 hours | 12 hours |
| Production system impaired | N/A | N/A | 4 hours | 4 hours | 4 hours |
| Production system down | N/A | N/A | 1 hour | 1 hour | 1 hour |
| Business/mission-critical system down | N/A | N/A | N/A | **30 minutes** | **15 minutes** |

---

## Key Details for Each Plan

### Basic (Free)
- Access to AWS documentation, whitepapers, and support forums
- AWS Personal Health Dashboard
- 7 core Trusted Advisor checks
- No technical support cases

### Developer ($29+/month)
- Email support during business hours
- 1 primary contact can open cases
- General guidance: 24 business hours
- System impaired: 12 business hours
- Best for: development and testing environments

### Business ($100+/month)
- 24/7 phone, email, and chat support
- Unlimited contacts
- **Full Trusted Advisor checks**
- AWS Support API access
- Third-party software support
- Infrastructure Event Management (for additional fee)
- Best for: production workloads

### Enterprise On-Ramp ($5,500+/month)
- Everything in Business, plus:
- **Pool of Technical Account Managers (TAMs)**
- Concierge Support Team for billing/account
- Infrastructure Event Management (1 per year)
- 30-minute response for business-critical system down
- Best for: business-critical workloads

### Enterprise ($15,000+/month)
- Everything in Enterprise On-Ramp, plus:
- **Designated Technical Account Manager (TAM)**
- **15-minute response** for business/mission-critical system down
- Concierge Support Team
- Infrastructure Event Management (unlimited)
- Operations reviews and Well-Architected reviews
- Best for: mission-critical workloads

---

## Trusted Advisor Checks

### 7 Core Checks (Basic + Developer)
1. S3 Bucket Permissions
2. Security Groups — Specific Ports Unrestricted
3. IAM Use
4. MFA on Root Account
5. EBS Public Snapshots
6. RDS Public Snapshots
7. Service Limits (now called Service Quotas)

### Full Checks (Business + Enterprise On-Ramp + Enterprise)
All checks across 5 categories:
- **Cost Optimization:** idle resources, underutilized instances
- **Performance:** over-provisioned resources, service limits
- **Security:** open ports, IAM best practices, MFA
- **Fault Tolerance:** backups, Multi-AZ, redundancy
- **Service Limits:** usage approaching service quotas

---

## Quick Decision Guide

| Need | Minimum Plan |
|------|-------------|
| Just experimenting/learning | Basic |
| Email support for dev/test | Developer |
| 24/7 phone support | Business |
| Full Trusted Advisor | Business |
| TAM (pool) | Enterprise On-Ramp |
| Designated TAM | Enterprise |
| 15-min response time | Enterprise |
| 30-min response time | Enterprise On-Ramp |
