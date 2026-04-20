# AWS Cloud Adoption Framework (CAF)

---

## Overview

The AWS Cloud Adoption Framework (AWS CAF) organizes guidance into **6 perspectives** across **2 capability areas** to help organizations plan and execute their cloud transformation.

| Capability Area | Perspectives |
|----------------|-------------|
| **Business Capabilities** | Business, People, Governance |
| **Technical Capabilities** | Platform, Security, Operations |

---

## 6 Perspectives — Detailed Breakdown

### 1. Business Perspective

| Aspect | Details |
|--------|---------|
| **Focus** | Ensuring cloud investments accelerate digital transformation and business outcomes |
| **Key Stakeholders** | CEO, CFO, COO, CIO, CDO |
| **Capabilities** | Strategy management, portfolio management, innovation management, product management, data monetization, business insight |

- Aligns IT strategy with business objectives
- Helps create a strong business case for cloud adoption
- Ensures business value is realized from cloud investments

### 2. People Perspective

| Aspect | Details |
|--------|---------|
| **Focus** | Organizational change management, talent, culture, and leadership |
| **Key Stakeholders** | CIO, COO, CTO, Cloud Director, HR |
| **Capabilities** | Culture evolution, organizational design, cloud fluency, change acceleration, transformation leadership |

- Bridges gap between technology and people
- Identifies skill gaps and training needs
- Develops organizational readiness for cloud

### 3. Governance Perspective

| Aspect | Details |
|--------|---------|
| **Focus** | Orchestrating cloud initiatives, maximizing benefits, minimizing transformation risks |
| **Key Stakeholders** | CIO, CTO, CFO, CDO, Chief Architect |
| **Capabilities** | Program & project management, benefits management, risk management, cloud financial management, application portfolio management, data governance, data curation |

- Ensures cloud investments are aligned with business priorities
- Manages budgets, risks, and compliance in the cloud
- Tracks benefits realization and ROI

### 4. Platform Perspective

| Aspect | Details |
|--------|---------|
| **Focus** | Building an enterprise-grade, scalable, hybrid cloud platform |
| **Key Stakeholders** | CTO, Technology Leaders, Architects, Engineers |
| **Capabilities** | Platform architecture, data architecture, platform engineering, data engineering, provisioning & orchestration, modern app development, CI/CD |

- Designs target-state cloud architecture
- Builds landing zones (secure multi-account environments)
- Implements CI/CD pipelines and infrastructure as code

### 5. Security Perspective

| Aspect | Details |
|--------|---------|
| **Focus** | Achieving confidentiality, integrity, and availability of data and workloads |
| **Key Stakeholders** | CISO, CCO, Internal Audit Leaders, Security Architects |
| **Capabilities** | Security governance, security assurance, identity & access management, threat detection, vulnerability management, infrastructure protection, data protection, application security, incident response |

- Defines security controls and policies
- Ensures compliance with regulatory requirements
- Implements detective, preventive, and responsive controls

### 6. Operations Perspective

| Aspect | Details |
|--------|---------|
| **Focus** | Ensuring cloud services are delivered at a level that meets business needs |
| **Key Stakeholders** | IT Operations Manager, SRE leads, Infrastructure & Cloud Directors |
| **Capabilities** | Observability, event management (AIOps), incident & problem management, change & release management, performance & capacity management, configuration management, patch management, availability & continuity management, application management |

- Defines operating model for cloud
- Automates operational tasks
- Monitors and optimizes service delivery

---

## CAF Stakeholder Quick-Reference Table

| Role | Primary Perspective(s) |
|------|----------------------|
| CEO | Business |
| CFO | Business, Governance |
| CIO | Business, People, Governance |
| CTO | People, Platform, Governance |
| CISO | Security |
| COO | Business, People |
| CDO (Data) | Business, Governance |
| HR Leaders | People |
| Cloud Architects | Platform |
| IT Ops Managers | Operations |
| Internal Audit | Security |

---

## CAF & Migration Readiness

### Cloud Transformation Journey Phases

1. **Envision** — Identify how cloud will accelerate business outcomes (Business & People perspectives)
2. **Align** — Identify gaps across the 6 perspectives; create an action plan (All perspectives)
3. **Launch** — Deliver pilot initiatives; demonstrate incremental business value
4. **Scale** — Expand production pilots and business value across the organization

### Migration Readiness Assessment (MRA)
- Evaluates an organization's readiness to migrate
- Uses the 6 CAF perspectives to identify strengths and gaps
- Produces a migration readiness score and action plan

---

## CAF and Migration Strategies (7 Rs)

The CAF helps determine which migration strategy (R) is appropriate for each workload:

| CAF Input | Migration Decision |
|-----------|-------------------|
| Business perspective identifies low-value app | → **Retire** |
| Governance perspective identifies compliance constraints | → **Retain** (until resolved) |
| Platform perspective finds no cloud-native benefit | → **Rehost** (lift & shift) |
| Operations perspective needs quick migration | → **Replatform** (lift, tinker, shift) |
| Business perspective finds SaaS alternative | → **Repurchase** (drop & shop) |
| Platform + Business identify high strategic value | → **Refactor** (re-architect) |
| Platform finds VMware workloads | → **Relocate** (hypervisor-level migration) |

---

## Exam Tips

- CAF has **6 perspectives**, NOT pillars (pillars belong to the Well-Architected Framework)
- **Business, People, Governance** = Business capabilities
- **Platform, Security, Operations** = Technical capabilities
- CAF is about **organizational readiness**, not just technical migration
- If a question asks "who benefits from X perspective," match the stakeholder table above
- CAF is used to **plan and guide** cloud adoption; the 7 Rs are used to **execute** migration
- The Cloud Transformation Journey has 4 phases: Envision → Align → Launch → Scale
