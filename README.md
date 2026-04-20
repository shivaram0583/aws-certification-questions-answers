# AWS Certified Cloud Practitioner (CLF-C02) — Exam Prep Repository

> A structured, exam-focused repository for mastering the AWS Certified Cloud Practitioner (CLF-C02) certification. Covers 50+ AWS services, 150+ practice questions, cheatsheets, flashcards, and revision notes — all in Markdown.

---

## What This Repo Is For

This repository is a **self-study and quick-revision resource** designed to help you pass the AWS Certified Cloud Practitioner exam (CLF-C02). It is organized by exam domains, AWS service categories, and difficulty levels. Whether you have 7 days or 21 days, there is a study plan for you.

**This repo will help you:**
- Understand all four exam domains at a foundational level
- Learn 50+ AWS services with exam-relevant details
- Practice with 150+ original, concept-based questions (medium to tough)
- Quickly revise using cheatsheets, flashcards, and one-liners
- Avoid common exam traps and confusion points

---

## CLF-C02 Exam Domain Summary

| Domain | Weight | Topics |
|--------|--------|--------|
| **Domain 1:** Cloud Concepts | 24% | Cloud value proposition, AWS Cloud economics, cloud architecture design principles |
| **Domain 2:** Security and Compliance | 30% | Shared responsibility model, AWS security services, compliance |
| **Domain 3:** Cloud Technology and Services | 34% | Deploying and operating in AWS, global infrastructure, core services |
| **Domain 4:** Billing, Pricing, and Support | 12% | Pricing models, billing, account structures, support resources |

**Exam basics:**
- 65 questions (50 scored, 15 unscored)
- 90 minutes
- Multiple choice and multiple response
- Passing score: 700 / 1000
- No penalty for wrong answers — always answer every question

---

## Study Plans

### 7-Day Sprint (Intensive)

| Day | Focus |
|-----|-------|
| 1 | Cloud Concepts + Well-Architected Framework + Global Infrastructure |
| 2 | IAM + Security services + Shared Responsibility Model |
| 3 | Compute services (EC2, Lambda, ECS, Fargate, Elastic Beanstalk) |
| 4 | Storage + Database services (S3, EBS, EFS, RDS, DynamoDB, Redshift) |
| 5 | Networking (VPC, CloudFront, Route 53, ELB) + Migration services |
| 6 | Billing, Pricing, Support Plans + Monitoring (CloudWatch, CloudTrail, Config) |
| 7 | Full practice questions + Cheatsheets + Flashcards review |

### 14-Day Balanced Plan

| Days | Focus |
|------|-------|
| 1–2 | Cloud Concepts domain + global infrastructure |
| 3–4 | Security and Compliance domain + all security services |
| 5–7 | Compute + Storage + Database services |
| 8–9 | Networking + Application Integration + Analytics |
| 10–11 | Management, Governance, Monitoring, Migration |
| 12 | Billing, Pricing, Support Plans |
| 13 | All cheatsheets + flashcards + comparisons |
| 14 | Full practice questions + review weak areas |

### 21-Day Deep Dive

| Days | Focus |
|------|-------|
| 1–3 | Cloud Concepts + Well-Architected Framework + CAF |
| 4–6 | Security domain in depth (IAM, Organizations, Shield, WAF, GuardDuty, KMS, etc.) |
| 7–9 | Compute services (EC2, Lambda, ECS, EKS, Fargate, Elastic Beanstalk) |
| 10–12 | Storage + Database (S3, EBS, EFS, Glacier, RDS, Aurora, DynamoDB, Redshift) |
| 13–14 | Networking (VPC, ELB, CloudFront, Route 53, Direct Connect, VPN, API Gateway) |
| 15–16 | Management and Governance (CloudFormation, Systems Manager, Control Tower, Trusted Advisor) |
| 17–18 | Monitoring (CloudWatch, CloudTrail, Config) + Migration + Analytics |
| 19 | Billing, Pricing, Support Plans, Cost Management |
| 20 | All cheatsheets + flashcards + comparisons + traps review |
| 21 | Full-length mock exam (all practice questions) + final review |

---

## Best Order to Revise Topics

1. **Cloud Concepts** — foundational vocabulary and principles
2. **Global Infrastructure** — Regions, AZs, Edge Locations
3. **IAM and Security** — core to every other domain
4. **Compute** — EC2, Lambda, containers
5. **Storage and Databases** — S3, EBS, RDS, DynamoDB
6. **Networking** — VPC, ELB, CloudFront, Route 53
7. **Monitoring and Management** — CloudWatch, CloudTrail, Config
8. **Application Integration** — SNS, SQS, EventBridge
9. **Migration and Transfer** — Snow Family, Migration Hub
10. **Billing, Pricing, and Support** — do this last, it builds on everything

---

## Repository Map

```
aws-clf-c02-prep/
│
├── README.md                          ← You are here
│
├── exam-overview/
│   ├── clf-c02-domains.md             ← Domain breakdown with topics
│   ├── exam-tips.md                   ← Exam-day strategy
│   ├── common-traps.md                ← Frequent confusion points
│   └── last-minute-revision.md        ← Final review sheet
│
├── knowledge-base/
│   ├── 01-cloud-concepts/             ← Domain 1 revision notes
│   ├── 02-security-and-compliance/    ← Domain 2 revision notes
│   ├── 03-cloud-technology-and-services/ ← Domain 3 revision notes
│   ├── 04-billing-pricing-and-support/   ← Domain 4 revision notes
│   └── service-index.md               ← Master index of all services
│
├── services/                          ← Detailed service files (50+)
│   ├── compute/
│   ├── storage/
│   ├── database/
│   ├── networking/
│   ├── security/
│   ├── monitoring/
│   ├── migration/
│   ├── analytics/
│   ├── management-governance/
│   └── end-user-and-business-apps/
│
├── practice-questions/                ← 150+ original questions
│   ├── domain-wise/
│   ├── service-wise/
│   ├── mixed-medium.md
│   ├── mixed-tough.md
│   ├── scenario-based.md
│   └── answer-key.md
│
├── cheatsheets/                       ← Quick-reference comparison sheets
│   ├── service-comparisons.md
│   ├── pricing-models.md
│   ├── shared-responsibility-model.md
│   ├── support-plans.md
│   ├── well-architected-framework.md
│   └── aws-global-infrastructure.md
│
└── flashcards/                        ← One-liners and facts
    ├── one-liners.md
    ├── important-differences.md
    └── must-remember-facts.md
```

---

## Exam Strategy Tips

1. **Eliminate wrong answers first** — usually 2 options are clearly wrong
2. **Look for AWS-managed keywords** — "fully managed," "serverless," "no infrastructure"
3. **"Most cost-effective"** = think Spot Instances, S3 Intelligent-Tiering, Savings Plans
4. **"Least operational overhead"** = think managed/serverless services
5. **"Shared responsibility"** — if it's physical/infrastructure, it's AWS; if it's data/config, it's you
6. **Never leave a question blank** — no penalty for guessing
7. **Flag and return** — don't spend more than 90 seconds on any question
8. **Watch for "MOST" and "LEAST"** — the question often has multiple correct-ish answers, pick the best/worst

---

## Contributing

This is a personal study resource. If you find errors or want to suggest improvements, feel free to open an issue or pull request.

---

## Disclaimer

This repository contains **original content** created for exam preparation purposes. It does not contain real exam questions. All content is aligned to the [AWS CLF-C02 exam guide](https://aws.amazon.com/certification/certified-cloud-practitioner/). AWS service names and descriptions are used in accordance with AWS documentation.

---

**Good luck with your exam!**
