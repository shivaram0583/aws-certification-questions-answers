# Mixed Practice Questions — Tough Difficulty

---

## Q126. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company needs a database that can handle millions of requests per second with single-digit millisecond latency and automatically scales throughput capacity. The data model uses key-value pairs. Which AWS service is the best fit?

A. Amazon RDS
B. Amazon Aurora
C. Amazon DynamoDB
D. Amazon ElastiCache

**Correct Answer:** C

**Explanation:** Amazon DynamoDB is a fully managed NoSQL database designed for key-value and document data models with single-digit millisecond performance at any scale. It supports automatic scaling of throughput. RDS and Aurora are relational databases and are not optimized for key-value access at this scale. ElastiCache is an in-memory caching layer, not a primary database.

**Exam Tip:** Key-value + millisecond latency + auto-scaling throughput = DynamoDB. Don't confuse ElastiCache (caching layer) with DynamoDB (primary database).

---

## Q127. [Difficulty: Tough] [Domain: Security and Compliance]

Which TWO of the following are responsibilities of the customer under the AWS Shared Responsibility Model? (Choose TWO)

A. Patching the guest operating system on EC2 instances
B. Physical security of edge locations
C. Encryption of data at rest in Amazon S3
D. Decommissioning of storage hardware
E. Maintaining the firmware of the network infrastructure

**Correct Answer:** A, C

**Explanation:** Customers are responsible for patching the guest OS on EC2 instances and for encrypting their data at rest (e.g., enabling S3 encryption). Physical security of edge locations, decommissioning storage hardware, and maintaining network firmware are all AWS responsibilities as part of "security of the cloud."

**Exam Tip:** Guest OS patching and data encryption are the two most commonly tested customer responsibilities. AWS handles everything physical and below the hypervisor.

---

## Q128. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A company runs a workload that must run uninterrupted for 3 years. The workload requires a specific EC2 instance type in a specific Availability Zone. Which purchasing option provides the GREATEST cost savings?

A. On-Demand Instances
B. Convertible Reserved Instances
C. Standard Reserved Instances with All Upfront payment
D. Spot Instances

**Correct Answer:** C

**Explanation:** Standard Reserved Instances with All Upfront payment for 3 years provide the greatest discount (up to 72%). Convertible RIs offer flexibility to change instance types but provide a smaller discount. On-Demand has no discount. Spot Instances offer large discounts but can be interrupted, making them unsuitable for workloads that must run uninterrupted. Since the workload requires a specific instance type, Convertible RIs' flexibility isn't needed.

**Exam Tip:** Greatest savings = Standard RI + 3 years + All Upfront. If the question says "cannot be interrupted," Spot is immediately eliminated.

---

## Q129. [Difficulty: Tough] [Domain: Cloud Concepts]

Which THREE of the following are pillars of the AWS Well-Architected Framework? (Choose THREE)

A. Sustainability
B. Cost Optimization
C. Automation
D. Reliability
E. Elasticity
F. Redundancy

**Correct Answer:** A, B, D

**Explanation:** The six pillars of the AWS Well-Architected Framework are: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability. Automation, Elasticity, and Redundancy are important concepts in AWS but are not pillars of the framework. Sustainability was added as the sixth pillar.

**Exam Tip:** The 6 pillars mnemonic: **O**perational Excellence, **S**ecurity, **R**eliability, **P**erformance Efficiency, **C**ost Optimization, **S**ustainability → "OS RPCS."

---

## Q130. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company wants to query data stored in Amazon S3 using standard SQL without loading the data into a separate database. Which service should they use?

A. Amazon Redshift
B. Amazon RDS
C. Amazon Athena
D. AWS Glue

**Correct Answer:** C

**Explanation:** Amazon Athena is a serverless interactive query service that lets you analyze data directly in S3 using standard SQL. There is no infrastructure to manage and you pay only for the queries you run. Redshift requires loading data into a data warehouse. RDS is a managed relational database. Glue is an ETL service for data preparation, not for ad-hoc SQL queries.

**Exam Tip:** SQL queries directly on S3 = Athena. If data needs to be loaded first, it's Redshift. If data needs to be transformed before analysis, it's Glue.

---

## Q131. [Difficulty: Tough] [Domain: Security and Compliance]

A company discovers that an IAM user's access keys have been exposed in a public GitHub repository. Which TWO actions should they take IMMEDIATELY? (Choose TWO)

A. Delete the AWS account
B. Deactivate and rotate the exposed access keys
C. Review AWS CloudTrail logs for unauthorized activity
D. Wait for AWS to automatically revoke the keys
E. Change the region of all resources

**Correct Answer:** B, C

**Explanation:** The immediate actions are to deactivate the compromised access keys (and create new ones) and to review CloudTrail logs to identify any unauthorized actions taken with the exposed credentials. Deleting the account is extreme and unnecessary. AWS does not automatically revoke exposed keys. Changing regions does not address compromised credentials.

**Exam Tip:** Compromised credentials → deactivate/rotate keys + check CloudTrail. AWS will NOT automatically fix credential leaks for you.

---

## Q132. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A company has multiple departments using separate AWS accounts. They want to share Reserved Instance discounts across all accounts and receive a single bill. Which combination of features enables this?

A. AWS Budgets and AWS Cost Explorer
B. AWS Organizations with Consolidated Billing
C. AWS Marketplace and AWS License Manager
D. IAM roles with cross-account access

**Correct Answer:** B

**Explanation:** AWS Organizations with Consolidated Billing enables a single bill for all member accounts and automatically shares Reserved Instance and Savings Plans discounts across the organization. Budgets and Cost Explorer are cost management tools but don't share discounts. Marketplace is for software. IAM cross-account roles manage access, not billing.

**Exam Tip:** Share RI discounts + single bill = Organizations with Consolidated Billing. This is one of the most heavily tested billing concepts.

---

## Q133. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company needs to migrate 80 TB of data from their on-premises data center to Amazon S3. Their internet connection is 100 Mbps. Which AWS service provides the fastest and most cost-effective transfer method?

A. AWS DataSync over the internet
B. AWS Direct Connect
C. AWS Snowball Edge
D. Amazon S3 Transfer Acceleration

**Correct Answer:** C

**Explanation:** At 100 Mbps, transferring 80 TB over the internet would take approximately 74 days. AWS Snowball Edge is a physical device that can hold up to 80 TB of data and be shipped to AWS, completing the transfer in about a week. Direct Connect takes weeks to set up. DataSync and S3 Transfer Acceleration still rely on available bandwidth.

**Exam Tip:** Large data + slow/limited internet = Snow Family. Do the mental math: if internet transfer would take weeks, physical shipping is faster.

---

## Q134. [Difficulty: Tough] [Domain: Security and Compliance]

Which AWS service protects web applications from common exploits like SQL injection and cross-site scripting (XSS)?

A. AWS Shield
B. Amazon GuardDuty
C. AWS WAF
D. Amazon Inspector

**Correct Answer:** C

**Explanation:** AWS WAF (Web Application Firewall) protects web applications from common web exploits like SQL injection and XSS by letting you create rules that filter malicious traffic. Shield protects against DDoS attacks (Layer 3/4). GuardDuty detects threats using threat intelligence. Inspector assesses application vulnerabilities through scanning.

**Exam Tip:** SQL injection / XSS / web exploits = WAF. DDoS = Shield. The exam tests this distinction frequently. WAF works at Layer 7 (application); Shield works at Layer 3/4 (network).

---

## Q135. [Difficulty: Tough] [Domain: Cloud Concepts]

A company wants to follow the AWS Well-Architected Framework to improve their existing workloads. Which AWS tool helps them review their architecture against best practices and provides recommendations?

A. AWS Trusted Advisor
B. AWS Well-Architected Tool
C. AWS Config
D. AWS Systems Manager

**Correct Answer:** B

**Explanation:** The AWS Well-Architected Tool helps you review your workloads against the Well-Architected Framework's best practices across all six pillars. It provides a specific improvement plan. Trusted Advisor gives general best-practice checks but is not organized by Well-Architected pillars. Config tracks resource configurations. Systems Manager manages infrastructure.

**Exam Tip:** Don't confuse Trusted Advisor with the Well-Architected Tool. Trusted Advisor = automated checks. Well-Architected Tool = structured architecture review against the 6 pillars.

---

## Q136. [Difficulty: Tough] [Domain: Cloud Technology and Services]

Which TWO services can be used to decouple application components so they can run and scale independently? (Choose TWO)

A. Amazon SQS
B. Amazon CloudFront
C. Amazon SNS
D. Amazon VPC
E. Amazon Route 53

**Correct Answer:** A, C

**Explanation:** Amazon SQS (Simple Queue Service) decouples components using message queues, and Amazon SNS (Simple Notification Service) decouples components using a publish-subscribe messaging model. CloudFront is a CDN. VPC provides networking isolation. Route 53 is a DNS service. Neither CloudFront, VPC, nor Route 53 are messaging or decoupling services.

**Exam Tip:** Decoupling = SQS (queues) and SNS (pub/sub). If the question mentions "loose coupling" or "independent scaling," look for SQS and SNS.

---

## Q137. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A company runs a batch processing job that can be interrupted and resumed at any time. The job has flexible start and end times. Which EC2 pricing option provides the MOST cost savings?

A. On-Demand Instances
B. Reserved Instances
C. Spot Instances
D. Dedicated Hosts

**Correct Answer:** C

**Explanation:** Spot Instances offer up to 90% discount compared to On-Demand prices and are ideal for workloads that are fault-tolerant and can handle interruptions. Batch processing with flexible timing is a classic Spot Instance use case. On-Demand has no discount. Reserved Instances require a commitment. Dedicated Hosts are the most expensive option and are used for licensing requirements.

**Exam Tip:** Interruptible + flexible timing = Spot. The exam will try to trick you with RIs (more savings than On-Demand but less than Spot for interruptible workloads).

---

## Q138. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company needs to track all API calls made in their AWS account for governance, compliance, and operational auditing. Which service should they use?

A. Amazon CloudWatch
B. AWS CloudTrail
C. AWS Config
D. Amazon GuardDuty

**Correct Answer:** B

**Explanation:** AWS CloudTrail records all API calls made in your AWS account, including who made the call, the source IP address, and when it was made. It is essential for governance, compliance, and auditing. CloudWatch monitors metrics and logs. Config tracks resource configuration changes. GuardDuty detects threats.

**Exam Tip:** API call logging / "who did what" = CloudTrail. Performance metrics / alarms = CloudWatch. Resource configuration history = Config. These three are commonly confused.

---

## Q139. [Difficulty: Tough] [Domain: Security and Compliance]

A company uses AWS Organizations to manage multiple accounts. They want to enforce policies that restrict member accounts from launching EC2 instances in unapproved regions. Which feature should they use?

A. IAM policies
B. AWS Config rules
C. Service Control Policies (SCPs)
D. Security groups

**Correct Answer:** C

**Explanation:** Service Control Policies (SCPs) in AWS Organizations allow you to centrally control the maximum available permissions for member accounts. You can use SCPs to restrict which regions accounts can use. IAM policies apply within a single account. Config rules detect non-compliant resources but don't prevent actions. Security groups control network traffic, not service permissions.

**Exam Tip:** Organization-wide restrictions = SCPs. Account-level permissions = IAM policies. SCPs override IAM policies — even an admin in a member account cannot bypass an SCP.

---

## Q140. [Difficulty: Tough] [Domain: Cloud Concepts]

A company wants to adopt a cloud-native architecture that uses small, independently deployable services that communicate via APIs. Which architectural pattern does this describe?

A. Monolithic architecture
B. Serverless architecture
C. Microservices architecture
D. Event-driven architecture

**Correct Answer:** C

**Explanation:** Microservices architecture involves building applications as a collection of small, independent services that communicate via APIs. Each service can be developed, deployed, and scaled independently. Monolithic architecture is a single, tightly coupled application. Serverless refers to not managing servers. Event-driven architecture processes events asynchronously. While microservices can be serverless or event-driven, the pattern described is specifically microservices.

**Exam Tip:** Small + independent + API communication = microservices. The exam may pair this with AWS services like ECS, EKS, or Lambda that support microservices.

---
