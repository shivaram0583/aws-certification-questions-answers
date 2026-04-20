# Domain 1: Cloud Concepts — Practice Questions

---

## Q1. [Difficulty: Medium] [Domain: Cloud Concepts]

Which of the following is a benefit of cloud computing that allows a company to avoid the need to predict future infrastructure requirements?

A. High availability
B. Economies of scale
C. Elasticity
D. Fault tolerance

**Correct Answer:** C

**Explanation:** Elasticity is the ability to acquire resources as you need them and release resources when you no longer need them. This means you don't have to guess capacity upfront. High availability refers to systems that are always accessible. Economies of scale refers to pricing benefits from aggregate usage. Fault tolerance refers to the ability to continue operating despite component failures.

**Exam Tip:** Elasticity = scale up/down automatically. No guessing capacity = elasticity.

---

## Q2. [Difficulty: Medium] [Domain: Cloud Concepts]

A company wants to reduce the time it takes to deploy applications from weeks to minutes and easily reach users in multiple geographic locations. Which advantage of cloud computing does this describe?

A. Trade capital expense for variable expense
B. Stop guessing capacity
C. Increase speed and agility
D. Benefit from massive economies of scale

**Correct Answer:** C

**Explanation:** Increase speed and agility means you can deploy resources and applications in minutes instead of weeks. Going global in minutes is a related cloud advantage. Capital expense vs variable expense is about payment models. Stop guessing capacity is about elasticity. Economies of scale is about reduced pricing.

**Exam Tip:** "Deploy quickly" or "go global fast" = speed and agility.

---

## Q3. [Difficulty: Tough] [Domain: Cloud Concepts]

A company is evaluating the AWS Cloud Adoption Framework (AWS CAF). Which THREE of the following are perspectives in the AWS CAF? (Choose THREE)

A. Governance
B. Architecture
C. Security
D. Operations
E. Networking
F. Development

**Correct Answer:** A, C, D

**Explanation:** The 6 AWS CAF perspectives are: Business, People, Governance, Platform, Security, and Operations. Architecture, Networking, and Development are not CAF perspectives. Platform covers technical workloads but is not called "Architecture."

**Exam Tip:** CAF perspectives mnemonic: **B**ig **P**eople **G**overn **P**latform **S**ecurity **O**perations.

---

## Q4. [Difficulty: Medium] [Domain: Cloud Concepts]

Which pillar of the AWS Well-Architected Framework focuses on using computing resources efficiently and maintaining efficiency as demand changes?

A. Reliability
B. Cost Optimization
C. Performance Efficiency
D. Operational Excellence

**Correct Answer:** C

**Explanation:** Performance Efficiency is about using computing resources efficiently to meet system requirements and maintaining that efficiency as demand changes and technologies evolve. Reliability is about recovery from failures. Cost Optimization is about avoiding unnecessary costs. Operational Excellence is about running and monitoring systems.

**Exam Tip:** Performance Efficiency = right resource type + right size + adapt to changing demand.

---

## Q5. [Difficulty: Medium] [Domain: Cloud Concepts]

Which cloud computing model allows a company to pay only for the IT resources it consumes, with no long-term contracts or upfront charges?

A. Capital expenditure (CapEx)
B. Pay-as-you-go pricing
C. Reserved pricing
D. Fixed-rate pricing

**Correct Answer:** B

**Explanation:** Pay-as-you-go (on-demand) pricing means you pay only for what you use with no upfront commitments. CapEx involves large upfront investments in hardware. Reserved pricing requires a 1–3 year commitment. Fixed-rate pricing is not an AWS model.

**Exam Tip:** On-Demand = pay-as-you-go = no commitment = variable expense (OpEx).

---

## Q6. [Difficulty: Tough] [Domain: Cloud Concepts]

A company is planning to migrate its on-premises data center to AWS. According to the 7 Rs of migration strategies, which strategy involves moving an application to the cloud with minimal changes?

A. Refactor
B. Rehost
C. Repurchase
D. Replatform

**Correct Answer:** B

**Explanation:** Rehost (lift and shift) means moving the application as-is to the cloud without making any code changes. Replatform (lift, tinker, and shift) involves making a few optimizations during migration. Refactor involves re-architecting the application for cloud-native features. Repurchase means switching to a different product (e.g., moving to SaaS).

**Exam Tip:** Rehost = lift and shift = minimal changes. Replatform = lift, tinker, shift = some optimizations.

---

## Q7. [Difficulty: Medium] [Domain: Cloud Concepts]

What is the primary benefit of "economies of scale" in cloud computing?

A. You can deploy resources in any Region
B. Aggregate usage from many customers results in lower pay-as-you-go prices
C. You can scale your infrastructure automatically
D. You eliminate the need for a data center team

**Correct Answer:** B

**Explanation:** Economies of scale means that because AWS aggregates usage from hundreds of thousands of customers, it can achieve higher economies of scale, translating into lower pay-as-you-go prices. Deploying in any Region is global reach. Automatic scaling is elasticity. Eliminating the data center team is operational benefit.

**Exam Tip:** Economies of scale = AWS buys in bulk → lower prices for everyone.

---

## Q8. [Difficulty: Medium] [Domain: Cloud Concepts]

Which of the following is a design principle of the AWS Well-Architected Framework?

A. Implement the largest possible instance sizes
B. Manually provision capacity based on periodic forecasts
C. Design for failure and plan for recovery
D. Use a single Availability Zone for simplicity

**Correct Answer:** C

**Explanation:** "Design for failure" is a core AWS design principle — anticipate failures and design systems that automatically recover. Large instances go against right-sizing. Manual provisioning goes against automation. A single AZ provides no redundancy.

**Exam Tip:** AWS always wants you to design for failure, use multiple AZs, and automate recovery.

---

## Q9. [Difficulty: Tough] [Domain: Cloud Concepts]

Which of the following BEST describes the concept of "agility" in the context of cloud computing?

A. The ability to protect data through encryption
B. The ability to quickly provision and deprovision resources to experiment and innovate
C. The ability to automatically recover from failure
D. The ability to deploy applications across multiple Regions

**Correct Answer:** B

**Explanation:** Agility in cloud computing means the ability to quickly experiment, test new ideas, and innovate because resources can be provisioned in minutes and released when no longer needed. Encryption relates to security. Automatic recovery relates to reliability. Multi-Region deployment relates to global reach.

**Exam Tip:** Agility = speed to experiment, innovate, and fail fast without large upfront investments.

---

## Q10. [Difficulty: Medium] [Domain: Cloud Concepts]

A company currently manages its own servers and wants to move to the cloud to reduce the time its IT staff spends managing infrastructure. Which cloud benefit addresses this need?

A. Global infrastructure
B. Elasticity
C. Focusing on business differentiators instead of infrastructure management
D. Pay-as-you-go pricing

**Correct Answer:** C

**Explanation:** One of the key benefits of cloud computing is that companies can stop spending money on running and maintaining data centers, allowing IT teams to focus on projects that differentiate the business. Global infrastructure is about geographic reach. Elasticity is about scaling. Pay-as-you-go is about payment model.

**Exam Tip:** "Focus on business, not infrastructure" = stop spending money on data center management.

---

## Q76. [Difficulty: Medium] [Domain: Cloud Concepts]

Which pillar of the AWS Well-Architected Framework focuses on protecting data, systems, and assets through risk assessments and mitigation strategies?

A. Reliability
B. Security
C. Performance Efficiency
D. Operational Excellence

**Correct Answer:** B

**Explanation:** The Security pillar focuses on protecting information and systems. Key areas include identity and access management, detective controls, infrastructure protection, data protection, and incident response. Reliability focuses on recovery. Performance Efficiency focuses on resource optimization. Operational Excellence focuses on operations and monitoring.

**Exam Tip:** Security pillar = protect data + manage access + detect threats + respond to incidents.

---

## Q77. [Difficulty: Tough] [Domain: Cloud Concepts]

Which pillar of the AWS Well-Architected Framework was added most recently and focuses on reducing the environmental impact of running cloud workloads?

A. Cost Optimization
B. Reliability
C. Sustainability
D. Operational Excellence

**Correct Answer:** C

**Explanation:** The Sustainability pillar was added as the sixth pillar of the Well-Architected Framework. It focuses on minimizing the environmental impact of cloud workloads through efficient resource usage, maximizing utilization, and adopting more efficient hardware and software. The original five pillars are Operational Excellence, Security, Reliability, Performance Efficiency, and Cost Optimization.

**Exam Tip:** 6 pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability (newest).

---

## Q78. [Difficulty: Medium] [Domain: Cloud Concepts]

In the AWS Cloud Adoption Framework (CAF), which perspective helps stakeholders understand how to update staff skills and organizational processes to align with cloud best practices?

A. Business perspective
B. People perspective
C. Governance perspective
D. Platform perspective

**Correct Answer:** B

**Explanation:** The People perspective focuses on organizational change management, training, and skills development to prepare teams for cloud adoption. It addresses culture, organizational structure, and new skills needed. Business perspective covers business outcomes. Governance perspective covers risk and compliance. Platform perspective covers technical architecture.

**Exam Tip:** CAF People perspective = training, skills, org change management, culture. Business = ROI, outcomes. Governance = risk, compliance.

---

## Q79. [Difficulty: Tough] [Domain: Cloud Concepts]

Which of the following are among the six advantages of cloud computing as defined by AWS? (Choose THREE)

A. Increase speed and agility
B. Guarantee zero downtime for all services
C. Trade fixed expense for variable expense
D. Benefit from massive economies of scale
E. Eliminate all security responsibilities
F. Maintain full control over physical hardware

**Correct Answer:** A, C, D

**Explanation:** The 6 advantages of cloud computing are: (1) Trade fixed expense for variable expense, (2) Benefit from massive economies of scale, (3) Stop guessing capacity, (4) Increase speed and agility, (5) Stop spending money running and maintaining data centers, (6) Go global in minutes. AWS does not guarantee zero downtime, eliminate all security responsibilities, or give control over physical hardware.

**Exam Tip:** Memorize all 6 advantages. Common distractors: "zero downtime" and "eliminate security responsibilities" — both are FALSE.

---

## Q80. [Difficulty: Medium] [Domain: Cloud Concepts]

A company wants to move its CRM system from on-premises to a SaaS-based solution like Salesforce instead of running it on AWS infrastructure. Which migration strategy does this describe?

A. Rehost
B. Replatform
C. Repurchase
D. Retire

**Correct Answer:** C

**Explanation:** Repurchase (also called "drop and shop") means replacing an existing application with a different product, typically a cloud-native or SaaS solution. Moving from a self-managed CRM to Salesforce is repurchasing. Rehost is lift and shift. Replatform makes a few optimizations. Retire means decommissioning the application.

**Exam Tip:** Repurchase = switch to a new product (usually SaaS). Rehost = lift and shift (same app on cloud). Retain = keep as-is on-premises.

---

## Q81. [Difficulty: Tough] [Domain: Cloud Concepts]

A company is evaluating the 7 Rs of migration strategies. They have a legacy application that is no longer used by any business unit. Which strategy should they apply?

A. Retain
B. Retire
C. Rehost
D. Refactor

**Correct Answer:** B

**Explanation:** Retire means decommissioning applications that are no longer needed. If a legacy application serves no business purpose, it should be retired rather than migrated, saving costs and reducing complexity. Retain means keeping it on-premises. Rehost migrates it as-is. Refactor re-architects it.

**Exam Tip:** 7 Rs: Rehost, Replatform, Repurchase, Refactor, Retire, Retain, Relocate. Retire = turn off unused apps.

---

## Q82. [Difficulty: Medium] [Domain: Cloud Concepts]

A company wants to understand the total cost difference between running infrastructure on-premises versus in the cloud, including hardware, software licenses, facilities, and IT staff. Which concept should they evaluate?

A. Pay-as-you-go pricing
B. Total Cost of Ownership (TCO)
C. Return on Investment (ROI)
D. Operational expenditure (OpEx)

**Correct Answer:** B

**Explanation:** Total Cost of Ownership (TCO) compares the full cost of running infrastructure on-premises (hardware, software, facilities, power, cooling, IT staff) versus in the cloud. TCO analysis often shows significant savings from cloud adoption. Pay-as-you-go is a pricing model. ROI measures investment returns. OpEx is a spending category.

**Exam Tip:** TCO = full cost comparison (on-prem vs cloud). Includes hidden costs like power, cooling, physical security, IT labor.

---

## Q83. [Difficulty: Tough] [Domain: Cloud Concepts]

Which of the following BEST describes the difference between Capital Expenditure (CapEx) and Operational Expenditure (OpEx) in the context of cloud computing?

A. CapEx is pay-as-you-go; OpEx is upfront investment
B. CapEx is upfront investment in physical infrastructure; OpEx is ongoing pay-as-you-go spending
C. Both models involve large upfront payments
D. OpEx requires long-term contracts; CapEx does not

**Correct Answer:** B

**Explanation:** CapEx involves large upfront investments in physical infrastructure (servers, data centers) that depreciate over time. OpEx involves paying for services as you use them with no upfront costs — this is the cloud model. Cloud computing shifts IT spending from CapEx (buying hardware) to OpEx (paying for usage).

**Exam Tip:** On-premises = CapEx (buy hardware upfront). Cloud = OpEx (pay as you go). Cloud converts CapEx → OpEx.

---

## Q84. [Difficulty: Medium] [Domain: Cloud Concepts]

A company has regulatory requirements that prevent its data from leaving the country. It wants to use cloud services but also maintain some workloads on-premises. Which cloud deployment model should they use?

A. Public cloud
B. Private cloud
C. Hybrid cloud
D. Multi-cloud

**Correct Answer:** C

**Explanation:** Hybrid cloud combines public cloud (AWS) with on-premises infrastructure, allowing sensitive workloads to remain on-premises while using the cloud for other workloads. This is ideal for companies with regulatory constraints that require some data to stay on-premises. Public cloud runs everything in AWS. Private cloud runs on dedicated infrastructure. Multi-cloud uses multiple cloud providers.

**Exam Tip:** Hybrid = cloud + on-premises together. Common reasons: regulatory requirements, gradual migration, legacy app dependencies.

---

## Q85. [Difficulty: Tough] [Domain: Cloud Concepts]

What is the key difference between elasticity and scalability in cloud computing?

A. Elasticity is manual; scalability is automatic
B. Elasticity refers to automatic, short-term scaling based on demand; scalability refers to the ability to handle growth by adding resources
C. Elasticity and scalability are the same concept
D. Scalability only applies to vertical scaling; elasticity only applies to horizontal scaling

**Correct Answer:** B

**Explanation:** Elasticity is the ability to automatically acquire and release resources in response to real-time demand changes (scale up/down dynamically). Scalability is the broader ability of a system to handle increased workload by adding resources (either vertically — bigger instance, or horizontally — more instances). Elasticity implies automation and speed; scalability implies the architectural ability to grow.

**Exam Tip:** Elasticity = automatic, real-time, dynamic scaling. Scalability = ability to grow (may be planned). Auto Scaling provides elasticity.

---

## Q86. [Difficulty: Medium] [Domain: Cloud Concepts]

What is the difference between high availability and fault tolerance?

A. They are the same thing
B. High availability means a system remains accessible despite failures; fault tolerance means a system continues operating without any impact during failures
C. Fault tolerance requires multiple Regions; high availability requires only one AZ
D. High availability is more expensive than fault tolerance

**Correct Answer:** B

**Explanation:** High availability means a system is designed to remain accessible and operational for a high percentage of time (e.g., 99.99% uptime), usually with brief failover time. Fault tolerance means a system continues operating with zero downtime — failures have no visible impact on users. Fault tolerance typically requires more redundancy and is more costly than high availability.

**Exam Tip:** High availability = minimal downtime (quick recovery). Fault tolerance = zero downtime (seamless operation during failure).

---

## Q87. [Difficulty: Medium] [Domain: Cloud Concepts]

Which of the following describes an AWS Region?

A. A single data center with redundant power and networking
B. A physical location with two or more Availability Zones
C. A content caching endpoint for CloudFront
D. A logical grouping of AWS accounts

**Correct Answer:** B

**Explanation:** An AWS Region is a geographic area that contains two or more Availability Zones (AZs). Each AZ consists of one or more data centers with redundant power, networking, and connectivity. Edge locations are used for CloudFront caching. An Organization is a logical grouping of accounts.

**Exam Tip:** Region = 2+ Availability Zones. AZ = 1+ data centers. Edge location = CloudFront/Route 53 caching point.

---

## Q88. [Difficulty: Tough] [Domain: Cloud Concepts]

A company wants to deploy an application that must survive the complete failure of any single data center. What is the MINIMUM architecture required?

A. Deploy in a single Availability Zone with multiple EC2 instances
B. Deploy across multiple Availability Zones within a single Region
C. Deploy across multiple Regions
D. Deploy using a single EC2 instance with EBS snapshots

**Correct Answer:** B

**Explanation:** Availability Zones are physically separate data centers within a Region. Deploying across multiple AZs ensures that if one data center (AZ) fails completely, the application continues running in another AZ. Multi-Region deployment provides even higher resilience but is not the minimum requirement. A single AZ deployment would not survive a data center failure.

**Exam Tip:** Single data center failure protection = Multi-AZ. Regional disaster protection = Multi-Region. Always deploy across at least 2 AZs.

---

## Q89. [Difficulty: Tough] [Domain: Cloud Concepts]

Which pillar of the AWS Well-Architected Framework focuses on the ability of a workload to consistently and correctly perform its intended functions, including the ability to operate and test the workload through its lifecycle?

A. Operational Excellence
B. Security
C. Reliability
D. Performance Efficiency

**Correct Answer:** C

**Explanation:** The Reliability pillar focuses on ensuring a workload performs its intended function correctly and consistently. It includes the ability to recover from failures, dynamically scale to meet demand, and mitigate disruptions such as misconfigurations or transient network issues. Key topics include foundations, change management, and failure management.

**Exam Tip:** Reliability = recover from failure + meet demand + avoid disruptions. Operational Excellence = run and monitor effectively.

---

## Q90. [Difficulty: Medium] [Domain: Cloud Concepts]

A company wants to refactor its monolithic application into microservices to take full advantage of cloud-native features like serverless computing and managed databases. Which migration strategy does this describe?

A. Rehost
B. Replatform
C. Refactor / Re-architect
D. Repurchase

**Correct Answer:** C

**Explanation:** Refactor (re-architect) involves redesigning the application architecture to take full advantage of cloud-native features. Breaking a monolith into microservices, adopting serverless, or using managed services are examples of refactoring. This strategy offers the most cloud benefits but requires the most effort. Rehost is lift and shift. Replatform is making minor optimizations. Repurchase is switching products.

**Exam Tip:** Refactor = re-architect for cloud-native. Most benefit, most effort. Rehost = least effort, least optimization.
