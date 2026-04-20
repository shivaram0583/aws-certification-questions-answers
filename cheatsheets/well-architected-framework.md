# Well-Architected Framework Cheatsheet

> The 6 pillars of the AWS Well-Architected Framework for CLF-C02.

---

## Overview

The AWS Well-Architected Framework helps cloud architects build secure, high-performing, resilient, and efficient infrastructure. It consists of **6 pillars** and provides best practices for designing and operating workloads in the cloud.

---

## The 6 Pillars

### 1. Operational Excellence
**Focus:** Run and monitor systems to deliver business value, and continually improve processes and procedures.

**Key Principles:**
- Perform operations as code (Infrastructure as Code)
- Make frequent, small, reversible changes
- Refine operations procedures frequently
- Anticipate failure and learn from operational events
- Use managed services to reduce operational burden

**AWS Services:** CloudFormation, CloudWatch, AWS Config, Systems Manager, CodePipeline

---

### 2. Security
**Focus:** Protect data, systems, and assets while delivering business value through risk assessments and mitigation strategies.

**Key Principles:**
- Implement a strong identity foundation (least privilege)
- Enable traceability (logging and auditing)
- Apply security at all layers
- Automate security best practices
- Protect data in transit and at rest
- Keep people away from data (reduce direct access)
- Prepare for security events

**AWS Services:** IAM, CloudTrail, GuardDuty, KMS, WAF, Shield, Inspector, Security Hub

---

### 3. Reliability
**Focus:** Ensure a workload performs its intended function correctly and consistently, and can recover from failures.

**Key Principles:**
- Automatically recover from failure
- Test recovery procedures
- Scale horizontally to increase availability
- Stop guessing capacity
- Manage change through automation

**AWS Services:** Auto Scaling, CloudWatch, Route 53 (health checks), Multi-AZ deployments, S3 (durability)

---

### 4. Performance Efficiency
**Focus:** Use computing resources efficiently to meet system requirements and maintain efficiency as demand changes.

**Key Principles:**
- Democratize advanced technologies (use managed services)
- Go global in minutes
- Use serverless architectures
- Experiment more often
- Consider mechanical sympathy (match technology to workload)

**AWS Services:** Lambda, CloudFront, Auto Scaling, ElastiCache, RDS Read Replicas

---

### 5. Cost Optimization
**Focus:** Avoid unnecessary costs and run systems to deliver business value at the lowest price point.

**Key Principles:**
- Implement cloud financial management
- Adopt a consumption model (pay for what you use)
- Measure overall efficiency
- Stop spending money on undifferentiated heavy lifting (use managed services)
- Analyze and attribute expenditure

**AWS Services:** Cost Explorer, Budgets, Trusted Advisor, Spot Instances, Reserved Instances, S3 Lifecycle

---

### 6. Sustainability
**Focus:** Minimize the environmental impacts of running cloud workloads.

**Key Principles:**
- Understand your impact
- Establish sustainability goals
- Maximize utilization
- Adopt more efficient hardware and software
- Use managed services (shared infrastructure)
- Reduce the downstream impact of your workloads

**AWS Services:** EC2 Auto Scaling (right-sizing), Graviton instances, Serverless services, S3 Lifecycle policies

---

## Pillar Comparison Table

| Pillar | Key Question | Focus Area |
|--------|-------------|------------|
| Operational Excellence | How do you run and monitor systems? | Automation, IaC, monitoring |
| Security | How do you protect information and systems? | IAM, encryption, logging |
| Reliability | How do you recover from failures? | Redundancy, scaling, backups |
| Performance Efficiency | How do you use resources efficiently? | Right-sizing, serverless, caching |
| Cost Optimization | How do you eliminate unnecessary costs? | Pricing models, right-sizing |
| Sustainability | How do you minimize environmental impact? | Efficient resources, managed services |

---

## Mnemonic: **"OSRPCS"** or **"Oh, Security Really Performs Cost Sustainably"**

1. **O**perational Excellence
2. **S**ecurity
3. **R**eliability
4. **P**erformance Efficiency
5. **C**ost Optimization
6. **S**ustainability

---

## AWS Well-Architected Tool

- Free AWS service that reviews your workloads against the 6 pillars
- Provides improvement recommendations
- Available in the AWS Management Console
- Generates reports with action items
- Not automated — requires manual input / review
