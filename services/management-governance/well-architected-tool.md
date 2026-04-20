# AWS Well-Architected Tool

## What it is
The AWS Well-Architected Tool helps you review your workloads against the six pillars of the AWS Well-Architected Framework. It provides a structured questionnaire and generates a list of improvement recommendations. It is a manual, self-service review process — not automated scanning.

## Category
Management & Governance

## Core use case
Reviewing and improving your cloud architecture against AWS best practices using the Well-Architected Framework.

## Key features
- **Workload reviews** — define a workload and answer questions about its architecture
- **Six pillars evaluated:**
  - Operational Excellence
  - Security
  - Reliability
  - Performance Efficiency
  - Cost Optimization
  - Sustainability
- **Improvement plan** — generates prioritized list of recommendations
- **Milestones** — track progress of improvements over time
- **Lens catalog** — apply additional lenses (e.g., Serverless, SaaS, Machine Learning)
- **Custom lenses** — create your own lenses for internal standards
- **Shareable reports** — export findings for stakeholders

## Pricing model
- **Completely FREE**
- No charge for using the tool or running reviews

## Security/compliance angle
- Identifies security risks and gaps in your architecture
- Helps align workloads with compliance best practices
- Recommendations include encryption, access control, and data protection
- IAM controls who can create/view workload reviews

## Common exam traps
- **It's a MANUAL review tool** — you answer questions, it does NOT automatically scan your infrastructure
- **Well-Architected Tool ≠ Trusted Advisor** — Trusted Advisor gives *automated recommendations*; the Well-Architected Tool is a *guided questionnaire*
- **6 pillars, not 5** — Sustainability was added as the 6th pillar
- The tool is free; it's the *review process* that requires effort
- Know the six pillar names — they appear frequently on the exam

## Compare with

| Service | Difference |
|---------|-----------|
| Trusted Advisor | Trusted Advisor provides *automated best-practice checks*; Well-Architected Tool is a *manual questionnaire-based review* |
| AWS Config | Config checks *resource compliance against rules*; Well-Architected Tool reviews *overall architecture design* |
| Security Hub | Security Hub *aggregates automated security findings*; Well-Architected Tool is a *manual architecture review* |

## Example scenario
Before launching a new production workload, your team uses the Well-Architected Tool to conduct a review. After answering questions about your architecture, the tool identifies that you lack multi-AZ deployment for your database (Reliability pillar) and recommends enabling server-side encryption on all S3 buckets (Security pillar). You create milestones to track fixes.

## Quick memory hook
**"Well-Architected Tool = Architecture Health Checkup"** — answer the questions, get a diagnosis. Think: *"6 pillars, manual review, free tool."*
