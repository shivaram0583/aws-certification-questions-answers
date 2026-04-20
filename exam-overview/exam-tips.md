# Exam Tips — CLF-C02

> Strategies and tips for the AWS Certified Cloud Practitioner exam.

---

## Before the Exam

- **Read each question twice** — AWS questions often have subtle keywords
- **Understand the question type** — single answer (radio) vs multiple response (checkbox)
- **Sleep well** — the exam is 90 minutes, not a marathon, but fatigue causes silly mistakes
- **Arrive early** — 15 minutes for testing center; 30 minutes for online proctored (system check)

---

## During the Exam

### Reading Strategy
1. Read the **last sentence first** — it usually contains the actual question
2. Identify the **key requirement**: cost, security, availability, least effort, etc.
3. Eliminate 2 obviously wrong answers
4. Choose between the remaining 2

### Time Management
- 65 questions in 90 minutes ≈ **1 minute 23 seconds per question**
- Don't spend more than 90 seconds on any question
- **Flag and move on** — come back to difficult ones
- You'll likely finish with 15–20 minutes to review

### Keywords That Guide Answers

| Keyword in Question | Think About |
|---------------------|-------------|
| "Most cost-effective" | Spot Instances, S3 Intelligent-Tiering, Savings Plans, serverless |
| "Least operational overhead" | Managed services, serverless (Lambda, Fargate, DynamoDB) |
| "High availability" | Multi-AZ, Auto Scaling, ELB, multiple Regions |
| "Durability" | S3 (11 9's), cross-region replication |
| "Real-time" | Kinesis, DynamoDB Streams |
| "Decoupled" | SQS, SNS, EventBridge |
| "Temporary credentials" | IAM Roles (not access keys) |
| "Audit" | CloudTrail |
| "Monitor performance" | CloudWatch |
| "Compliance reports" | AWS Artifact |
| "Centralized governance" | AWS Organizations, Control Tower |
| "Encryption keys" | KMS |
| "DDoS protection" | Shield, WAF |
| "Migrate databases" | AWS DMS |
| "Total cost of ownership" | AWS Pricing Calculator, Migration Evaluator |

### Answer Patterns
- If an answer mentions a service you've never heard of, it's probably wrong
- If two answers sound similar, one is likely the correct one
- AWS usually favors its **managed/serverless** solutions over self-managed
- "All of the above" is rarely correct in AWS exams

---

## Question Types

### Type 1: Single Answer Multiple Choice
- 4 options, pick 1
- Most common type
- Look for the **best** answer, not just a correct one

### Type 2: Multiple Response
- 5–6 options, pick 2–3
- Question will say "Choose TWO" or "Choose THREE"
- All selected answers must be correct — partial credit is not given

### Type 3: Scenario-Based
- Longer question with a business scenario
- Identify the core requirement (cost? security? availability?)
- Map the requirement to the right AWS service

---

## Common Mistakes to Avoid

1. **Confusing CloudTrail and CloudWatch** — Trail = API logs, Watch = metrics/alarms
2. **Mixing up Security Groups and NACLs** — SG = stateful + allow only; NACL = stateless + allow/deny
3. **Forgetting Shared Responsibility boundaries** — OS patches on EC2 = customer; RDS OS patches = AWS
4. **Assuming all services are regional** — IAM, CloudFront, Route 53, S3 (namespace) are global
5. **Confusing pricing models** — Reserved = commitment discount; Spot = up to 90% off but can be interrupted
6. **Not reading "NOT" or "LEAST"** — these invert the question

---

## After the Exam

- Results are immediate (pass/fail shown on screen)
- Detailed score report available within 5 business days
- Certificate available in AWS Certification portal
- Digital badge through Credly
- 50% discount voucher for next exam
- Valid for 3 years — recertify before expiry
