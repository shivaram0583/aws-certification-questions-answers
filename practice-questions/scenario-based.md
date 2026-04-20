# Scenario-Based Practice Questions

---

## Q141. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A retail company experiences a surge in web traffic during holiday sales events, which typically last 3-4 days. During the rest of the year, their traffic is steady and predictable. They want to ensure their application remains responsive during peak periods without paying for unused capacity during normal times.

Which AWS approach best addresses this requirement?

A. Purchase Reserved Instances sized for peak capacity
B. Use On-Demand Instances sized for peak capacity year-round
C. Use a baseline of Reserved Instances with Auto Scaling to add On-Demand Instances during peak traffic
D. Use Spot Instances for all workloads to minimize cost

**Correct Answer:** C

**Explanation:** A baseline of Reserved Instances handles the steady traffic cost-effectively, while Auto Scaling adds On-Demand Instances during traffic spikes and removes them when demand returns to normal. Sizing for peak year-round wastes money. Spot Instances can be interrupted, which is unacceptable for customer-facing retail applications during sales events.

**Exam Tip:** Steady baseline + variable spikes = Reserved Instances for baseline + Auto Scaling with On-Demand for peaks. This is the most cost-effective hybrid approach.

---

## Q142. [Difficulty: Tough] [Domain: Security and Compliance]

A healthcare company stores patient records in AWS and must comply with HIPAA regulations. Their compliance team needs to download AWS's HIPAA compliance documentation and sign a Business Associate Addendum (BAA) with AWS. The security team also needs to verify that their S3 buckets are not publicly accessible.

Which TWO AWS services address these requirements? (Choose TWO)

A. AWS Artifact for compliance documentation and the BAA
B. AWS Trusted Advisor for checking S3 bucket permissions
C. AWS CloudTrail for compliance documentation
D. Amazon GuardDuty for checking S3 bucket permissions
E. AWS Config for downloading the BAA

**Correct Answer:** A, B

**Explanation:** AWS Artifact provides compliance reports and agreements including the BAA for HIPAA. Trusted Advisor has a check that identifies S3 buckets with open access permissions. CloudTrail logs API calls but doesn't provide compliance documents. GuardDuty detects threats but isn't specifically for checking S3 permissions. Config tracks configurations but doesn't provide the BAA.

**Exam Tip:** Compliance reports + agreements = Artifact. S3 public access check = Trusted Advisor. These are commonly paired in healthcare/compliance scenarios.

---

## Q143. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A media company needs to process large video files uploaded by users. The processing takes 30-45 minutes per video and the workload is unpredictable — some days have 10 uploads, others have 500. The company wants a solution that scales automatically and they only want to pay for the actual processing time used.

Which architecture best meets these requirements?

A. A fleet of EC2 instances running 24/7 with video processing software
B. Amazon S3 event triggering an AWS Lambda function for processing
C. Amazon S3 event placing a message in Amazon SQS, processed by EC2 instances managed by Auto Scaling
D. An Amazon Lightsail instance with video processing software

**Correct Answer:** C

**Explanation:** Lambda functions have a maximum execution time of 15 minutes, so they cannot handle 30-45 minute video processing. The best approach is to use S3 events to place messages in SQS, with Auto Scaling EC2 instances consuming the queue. This decouples upload from processing and scales with demand. Running EC2 24/7 wastes money on low-volume days. Lightsail doesn't auto-scale.

**Exam Tip:** If processing time exceeds 15 minutes, Lambda is NOT suitable. Look for SQS + Auto Scaling EC2 as the alternative for long-running, variable workloads.

---

## Q144. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A multinational corporation has 15 departments, each with its own AWS account. The CFO wants a single monthly invoice, wants each department's costs tracked separately, and wants all accounts to benefit from aggregate volume discounts on S3 storage.

Which AWS feature satisfies ALL of these requirements?

A. AWS Budgets with separate budgets per department
B. AWS Cost Explorer with cost allocation tags
C. AWS Organizations with Consolidated Billing
D. Separate invoices with AWS Cost and Usage Reports

**Correct Answer:** C

**Explanation:** AWS Organizations with Consolidated Billing provides a single invoice for all member accounts, enables cost tracking per account (department), and aggregates usage across accounts for volume discounts. Budgets only sets alerts. Cost Explorer analyzes costs but doesn't consolidate billing. Separate invoices are the opposite of what's needed.

**Exam Tip:** When a question mentions single bill + volume discounts + multiple accounts, the answer is always Consolidated Billing through AWS Organizations.

---

## Q145. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A financial services company runs a critical trading application that requires the lowest possible network latency between their on-premises data center and their AWS VPC. The connection must be private and consistent, not traversing the public internet. They also need a backup connection in case the primary connection fails.

Which solution meets these requirements?

A. AWS VPN as the primary connection with a second VPN as backup
B. AWS Direct Connect as the primary connection with a VPN connection as backup
C. Two internet connections with Amazon CloudFront
D. AWS Transit Gateway with public internet routing

**Correct Answer:** B

**Explanation:** AWS Direct Connect provides a dedicated private network connection with consistent low latency that doesn't traverse the public internet. A VPN connection over the internet serves as a cost-effective backup. Two VPN connections would both traverse the internet and have variable latency. CloudFront is a CDN, not a private connectivity solution. Transit Gateway connects VPCs but doesn't provide private on-premises connectivity by itself.

**Exam Tip:** Lowest latency + private + consistent = Direct Connect. VPN = encrypted but uses public internet. Direct Connect + VPN backup is a common architecture pattern.

---

## Q146. [Difficulty: Medium] [Domain: Cloud Concepts]

A software development team wants to accelerate their release cycles. They currently deploy code manually to production servers every two weeks, which involves significant downtime and risk. They want to automate testing and deployment so that code changes can be pushed to production multiple times per day with minimal risk.

Which cloud concept does this scenario describe?

A. Infrastructure as Code
B. Continuous Integration and Continuous Delivery (CI/CD)
C. Microservices architecture
D. Serverless computing

**Correct Answer:** B

**Explanation:** CI/CD enables automated building, testing, and deployment of code changes, allowing frequent and reliable releases with minimal manual intervention. Infrastructure as Code manages infrastructure through code but doesn't address deployment automation directly. Microservices is an architecture pattern. Serverless eliminates server management but isn't specifically about deployment automation.

**Exam Tip:** Automated testing + frequent deployments + reduced risk = CI/CD. AWS services for CI/CD include CodeCommit, CodeBuild, CodeDeploy, and CodePipeline.

---

## Q147. [Difficulty: Tough] [Domain: Security and Compliance]

An e-commerce company hosts their web application behind an Application Load Balancer. They have been experiencing frequent Layer 7 attacks including SQL injection attempts and bot traffic. They also experienced a large-scale volumetric DDoS attack last month that took down their application for several hours.

Which combination of AWS services provides comprehensive protection against BOTH types of attacks?

A. AWS WAF and AWS Shield Standard
B. AWS WAF and AWS Shield Advanced
C. Amazon GuardDuty and AWS Shield Standard
D. AWS Inspector and Amazon Macie

**Correct Answer:** B

**Explanation:** AWS WAF protects against Layer 7 attacks like SQL injection and bot traffic by filtering HTTP/HTTPS requests. AWS Shield Advanced provides enhanced DDoS protection with 24/7 access to the AWS DDoS Response Team, financial protection against DDoS-related scaling costs, and advanced detection. Shield Standard provides basic DDoS protection but lacks the advanced features needed after a significant attack. GuardDuty detects threats but doesn't block them. Inspector and Macie don't address these attack types.

**Exam Tip:** Layer 7 attacks (SQL injection, XSS) = WAF. DDoS protection = Shield. For comprehensive protection, you need both. Shield Advanced is warranted when DDoS attacks have already caused significant impact.

---

## Q148. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A startup is building a mobile application that needs to send push notifications to millions of users simultaneously. They also need to deliver email confirmations for user registrations. They want managed services that require no infrastructure management.

Which TWO AWS services should they use? (Choose TWO)

A. Amazon SNS for push notifications
B. Amazon SQS for push notifications
C. Amazon SES for email delivery
D. Amazon CloudWatch for email delivery
E. Amazon Kinesis for push notifications

**Correct Answer:** A, C

**Explanation:** Amazon SNS (Simple Notification Service) supports push notifications to mobile devices, SMS, and other endpoints. Amazon SES (Simple Email Service) is designed for sending transactional and marketing emails at scale. SQS is a message queue service, not for push notifications. CloudWatch is for monitoring. Kinesis is for streaming data.

**Exam Tip:** Push notifications = SNS. Transactional/marketing email = SES. Messages between application components = SQS. Don't confuse SNS (notifications to users) with SQS (messages between services).

---

## Q149. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A government agency must ensure that all data stored in AWS remains within a specific geographic region due to data sovereignty laws. They also need to guarantee that their workloads are isolated from other AWS customers at the hardware level for certain classified workloads.

Which TWO AWS features address these requirements? (Choose TWO)

A. AWS Regions for data residency
B. Amazon CloudFront edge locations for data residency
C. Dedicated Hosts for hardware-level isolation
D. Security groups for hardware-level isolation
E. Availability Zones for hardware-level isolation

**Correct Answer:** A, C

**Explanation:** Selecting a specific AWS Region ensures data stays within that geographic area for data sovereignty compliance. Dedicated Hosts provide physical servers fully dedicated to your use, ensuring hardware-level isolation from other customers. CloudFront edge locations cache data globally, which violates data residency requirements. Security groups provide network-level isolation, not hardware-level. Availability Zones are separate data centers within a region but share hardware with other customers.

**Exam Tip:** Data must stay in a country/region = choose specific AWS Region. Hardware-level isolation = Dedicated Hosts. Don't confuse network isolation (security groups) with physical isolation (Dedicated Hosts).

---

## Q150. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A company's cloud team is new to AWS and has just deployed their first production workload. They want to receive automated recommendations for cost optimization, security improvements, performance, fault tolerance, and service limits. They currently have a Business Support plan.

Which AWS service provides these recommendations across all five categories?

A. AWS Config
B. AWS Well-Architected Tool
C. AWS Trusted Advisor
D. Amazon Inspector

**Correct Answer:** C

**Explanation:** AWS Trusted Advisor provides automated recommendations across five categories: cost optimization, security, fault tolerance, performance, and service limits. With a Business Support plan, the company has access to the full set of Trusted Advisor checks. The Well-Architected Tool requires manual workload reviews. Config tracks configuration changes. Inspector assesses security vulnerabilities.

**Exam Tip:** Five categories of automated checks = Trusted Advisor. Full access requires Business or Enterprise Support plan. Basic and Developer plans only get a limited set of checks.

---

## Q151. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A logistics company has a legacy on-premises inventory application running on Windows Server with a Microsoft SQL Server database. They want to migrate both the application and database to AWS with minimal code changes. The database should remain on Microsoft SQL Server.

Which migration approach and target services are most appropriate?

A. Rehost the application on Amazon EC2 and use Amazon RDS for SQL Server
B. Refactor the application to run on AWS Lambda and use Amazon DynamoDB
C. Replatform the application to AWS Elastic Beanstalk and use Amazon Aurora
D. Rebuild the application using Amazon ECS and use Amazon Redshift

**Correct Answer:** A

**Explanation:** Rehosting (lift-and-shift) the application on EC2 instances running Windows Server requires minimal code changes. Amazon RDS for SQL Server provides a managed SQL Server database. Refactoring to Lambda and DynamoDB requires significant changes and eliminates the SQL Server requirement. Aurora doesn't support SQL Server. Redshift is a data warehouse, not an OLTP database.

**Exam Tip:** Minimal code changes + keep same database engine = rehost (lift-and-shift). EC2 preserves the server environment. RDS preserves the database engine. This is the lowest-effort migration strategy.

---

## Q152. [Difficulty: Medium] [Domain: Security and Compliance]

A company is building a serverless application using AWS Lambda and Amazon API Gateway. The security team requires that all API calls to their backend are authenticated and that different users have different levels of access based on their role (admin, editor, viewer).

Which AWS service should be used to manage user authentication and role-based access?

A. AWS KMS
B. Amazon Cognito
C. AWS Shield
D. AWS WAF

**Correct Answer:** B

**Explanation:** Amazon Cognito provides user authentication, authorization, and user management for web and mobile applications. It supports role-based access control through user pool groups. KMS manages encryption keys. Shield protects against DDoS attacks. WAF protects against web exploits. None of these handle user authentication and role-based access.

**Exam Tip:** User sign-up/sign-in + role-based access for applications = Amazon Cognito. IAM is for AWS console/API access. Cognito is for application-level user management.

---

## Q153. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A data analytics firm collects clickstream data from their website at a rate of 500,000 events per second. They need to ingest this data in real-time, process it within seconds, and load the results into Amazon S3 for further analysis. The solution must handle variable traffic volumes and scale automatically.

Which AWS service is designed for this real-time data ingestion requirement?

A. Amazon SQS
B. Amazon Kinesis Data Streams
C. AWS Batch
D. Amazon EMR

**Correct Answer:** B

**Explanation:** Amazon Kinesis Data Streams is designed to continuously capture and process large streams of data records in real-time. It can handle hundreds of thousands of records per second and integrates with downstream processing and S3 storage. SQS is a message queue, not designed for high-throughput real-time streaming. AWS Batch is for batch processing jobs. EMR is for big data processing but isn't a real-time ingestion service.

**Exam Tip:** Real-time + high-throughput + streaming data = Kinesis. Batch processing = AWS Batch. Message queuing between components = SQS. These are fundamentally different patterns.

---

## Q154. [Difficulty: Medium] [Domain: Cloud Concepts]

A company operates a disaster recovery site in a second AWS Region that remains idle most of the time. When a disaster occurs in the primary Region, they want to quickly scale up resources in the DR Region and redirect traffic. They are looking for a balance between cost and recovery speed.

Which disaster recovery strategy does this describe?

A. Backup and Restore
B. Pilot Light
C. Warm Standby
D. Multi-Site Active/Active

**Correct Answer:** B

**Explanation:** Pilot Light maintains a minimal version of the environment in the DR Region (critical core components like databases are kept running). When disaster occurs, you rapidly scale up the remaining infrastructure. Backup and Restore is cheapest but slowest. Warm Standby runs a scaled-down but fully functional version. Multi-Site Active/Active runs full capacity in both regions and is the most expensive.

**Exam Tip:** Idle DR site + quick scale up = Pilot Light. Scaled-down but functional = Warm Standby. Cheapest = Backup/Restore. Fastest recovery = Multi-Site. Cost and speed increase together.

---

## Q155. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A company runs a machine learning training workload on GPU-powered EC2 instances. Each training job takes 6-10 hours and can be restarted from the last checkpoint if interrupted. The company runs 20-30 training jobs per week and is currently spending $50,000/month on On-Demand instances. They want to significantly reduce costs without changing their instance type or Region.

Which purchasing strategy provides the GREATEST cost reduction for this specific workload?

A. 1-year Standard Reserved Instances with Partial Upfront payment
B. Spot Instances with checkpointing enabled
C. 3-year Convertible Reserved Instances with All Upfront payment
D. Savings Plans with a 1-year commitment

**Correct Answer:** B

**Explanation:** Since the ML training jobs can be restarted from checkpoints if interrupted, Spot Instances are ideal and provide up to 90% savings. With checkpointing, interruptions cause minimal data loss. Reserved Instances offer 40-72% savings but Spot provides more. The workload's fault-tolerant nature (checkpoint and restart) makes it a perfect Spot candidate. Savings Plans offer less savings than Spot for this interruptible workload type.

**Exam Tip:** Can be interrupted + can resume from checkpoint = Spot Instances. ML training with checkpointing is a textbook Spot Instance use case. Spot provides the highest discount of any EC2 pricing option.

---

## Q156. [Difficulty: Medium] [Domain: Security and Compliance]

A bank recently migrated its workloads to AWS. The compliance team needs to prove to auditors that AWS data centers meet SOC 2 and ISO 27001 standards. Where can the compliance team download these audit reports without contacting AWS support?

A. AWS Trusted Advisor
B. AWS Artifact
C. AWS Config
D. AWS CloudTrail

**Correct Answer:** B

**Explanation:** AWS Artifact is a free, self-service portal where customers can download AWS compliance reports and certifications such as SOC 1/2/3, ISO 27001, PCI DSS, and HIPAA documentation. Trusted Advisor provides best practice checks. Config tracks resource configuration. CloudTrail logs API calls.

**Exam Tip:** "Download compliance reports" or "prove AWS compliance to auditors" = AWS Artifact. No support case needed.

---

## Q157. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A social media company stores user-uploaded photos in Amazon S3. They need to automatically generate a thumbnail version of each photo immediately after upload. The thumbnail generation takes about 3 seconds per image. They expect 50,000 uploads per day and want zero infrastructure management.

Which architecture is the MOST operationally efficient?

A. EC2 instances polling the S3 bucket for new objects
B. S3 event notification triggering an AWS Lambda function
C. Amazon ECS tasks running on EC2 instances
D. AWS Batch processing jobs

**Correct Answer:** B

**Explanation:** S3 event notifications can directly trigger Lambda functions on each PutObject event. Since thumbnail generation takes only 3 seconds (well within Lambda's 15-minute limit), Lambda is ideal. It scales automatically to handle 50,000 daily uploads, requires zero infrastructure management, and you pay only per invocation. EC2 polling adds unnecessary infrastructure. ECS and Batch add operational overhead.

**Exam Tip:** S3 upload + short processing time + zero infrastructure = S3 event → Lambda. This is one of the most commonly tested Lambda patterns.

---

## Q158. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company has a web application running on EC2 instances. The application reads data from Amazon RDS MySQL very frequently, and most of the reads return the same results. Database CPU utilization is consistently above 85%. The company wants to reduce database load without changing application code significantly.

Which AWS service can reduce the read load on the database?

A. Amazon Redshift
B. Amazon ElastiCache
C. Amazon DynamoDB
D. AWS Database Migration Service

**Correct Answer:** B

**Explanation:** Amazon ElastiCache (Redis or Memcached) is an in-memory caching service that sits between the application and the database. It caches frequently accessed data, dramatically reducing repeated read queries to RDS. Redshift is a data warehouse, not a caching layer. DynamoDB is a different database type. DMS migrates databases but doesn't reduce read load.

**Exam Tip:** Repeated reads + high database CPU = add a caching layer with ElastiCache. This is a classic pattern for RDS optimization.

---

## Q159. [Difficulty: Tough] [Domain: Security and Compliance]

A company deployed several EC2 instances in a public subnet. They notice that their instances are receiving unwanted SSH (port 22) traffic from the internet. They want to block all SSH access from the internet while still allowing HTTP (port 80) and HTTPS (port 443) traffic. Currently, the Security Group allows all inbound traffic.

What should they do?

A. Modify the Security Group to remove the rule allowing all inbound traffic and add rules allowing only ports 80 and 443
B. Modify the Network ACL to deny port 22 from all sources
C. Create an AWS WAF rule to block SSH traffic
D. Enable AWS Shield to block unwanted SSH connections

**Correct Answer:** A

**Explanation:** Security Groups are the primary method for controlling inbound/outbound traffic to EC2 instances. By removing the allow-all rule and adding specific rules for ports 80 and 443 only, SSH traffic will be implicitly denied (Security Groups deny all by default unless explicitly allowed). While NACL could also work, modifying the Security Group is the most direct and standard approach. WAF operates at Layer 7 (HTTP/HTTPS), not SSH. Shield is for DDoS protection.

**Exam Tip:** Security Groups deny everything by default — you only create allow rules. Removing the allow-all rule and adding specific port rules is the standard approach.

---

## Q160. [Difficulty: Medium] [Domain: Cloud Technology and Services]

An online learning platform wants to deliver video content to students located across North America, Europe, and Asia with the lowest possible latency. Their video files are stored in Amazon S3 in the us-east-1 Region.

Which AWS service should they use to improve video delivery performance globally?

A. S3 Cross-Region Replication
B. Amazon CloudFront
C. AWS Global Accelerator
D. Amazon Route 53

**Correct Answer:** B

**Explanation:** Amazon CloudFront is a CDN that caches content at 400+ edge locations worldwide. When students request videos, CloudFront serves them from the nearest edge location, dramatically reducing latency. S3 CRR would replicate data to other Regions but wouldn't cache at edge locations. Global Accelerator improves availability and performance for applications but isn't ideal for static content delivery. Route 53 is DNS.

**Exam Tip:** "Low latency content delivery globally" = CloudFront. It caches static content (videos, images, files) at edge locations close to users.

---

## Q161. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A hospital runs a patient management system on a single Amazon RDS PostgreSQL instance. The database must remain available even if an entire Availability Zone goes down. The hospital also needs the ability to recover data to any point within the last 7 days in case of accidental data corruption.

Which TWO RDS features address these requirements? (Choose TWO)

A. Multi-AZ deployment for Availability Zone failure protection
B. Read Replicas for Availability Zone failure protection
C. Automated backups with point-in-time recovery
D. Manual snapshots taken every 7 days
E. Amazon DynamoDB Global Tables

**Correct Answer:** A, C

**Explanation:** Multi-AZ deployment maintains a synchronous standby in another AZ with automatic failover if the primary AZ fails. Automated backups with point-in-time recovery (PITR) allow restoring the database to any second within the retention period (up to 35 days). Read Replicas are for performance, not automatic failover in standard RDS. Weekly manual snapshots can't recover to any arbitrary point. DynamoDB is a different service entirely.

**Exam Tip:** AZ failure protection = Multi-AZ. Recovery from data corruption = Point-in-time recovery. Read Replicas ≠ Multi-AZ.

---

## Q162. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A startup founder notices that AWS bills have been increasing unexpectedly. She wants to visualize spending trends over the past 6 months, break down costs by service, and forecast next month's spending based on current usage patterns.

Which AWS tool provides these capabilities?

A. AWS Budgets
B. AWS Cost Explorer
C. AWS Pricing Calculator
D. AWS Billing Dashboard

**Correct Answer:** B

**Explanation:** AWS Cost Explorer lets you visualize, understand, and manage AWS costs over time. It provides historical spending graphs, service-level breakdowns, filtering by tags/accounts, and spending forecasts. Budgets sets alerts against targets but doesn't provide rich visualization. Pricing Calculator estimates future costs for new services. Billing Dashboard shows current month summary but lacks historical analysis and forecasting.

**Exam Tip:** "Visualize past spending" + "forecast future costs" = Cost Explorer. "Alert me when I exceed a threshold" = Budgets. These work together but serve different purposes.

---

## Q163. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A streaming media company is designing a new application. They need a database that supports millions of read requests per second with microsecond read latency for user session data that changes frequently. The data has a simple key-value access pattern with no complex joins required.

Which database solution is MOST appropriate?

A. Amazon RDS for PostgreSQL with read replicas
B. Amazon DynamoDB with DAX (DynamoDB Accelerator)
C. Amazon Redshift
D. Amazon Aurora with ElastiCache

**Correct Answer:** B

**Explanation:** DynamoDB provides single-digit millisecond latency for key-value access patterns. Adding DAX (DynamoDB Accelerator) reduces read latency to microseconds with an in-memory cache. The data model (key-value, no joins) is perfect for DynamoDB. RDS with read replicas can't achieve microsecond latency. Redshift is for analytics. Aurora with ElastiCache could work but adds complexity for a simple key-value pattern.

**Exam Tip:** Key-value + microsecond reads = DynamoDB + DAX. Simple access pattern + extreme performance = DynamoDB, not RDS.

---

## Q164. [Difficulty: Medium] [Domain: Security and Compliance]

A DevOps engineer accidentally pushed AWS access keys to a public GitHub repository. The security team needs to determine what actions were performed using those compromised credentials in the past 48 hours.

Which AWS service should they use to investigate?

A. Amazon CloudWatch
B. AWS CloudTrail
C. Amazon GuardDuty
D. AWS Config

**Correct Answer:** B

**Explanation:** AWS CloudTrail records all API calls made in the AWS account, including the identity that made the call, the time, the source IP, and the action performed. The security team can filter CloudTrail events by the compromised access key ID to see all actions taken. CloudWatch monitors performance metrics. GuardDuty detects threats but CloudTrail provides the detailed audit trail. Config tracks resource configuration, not API calls.

**Exam Tip:** "Who did what with these credentials?" = CloudTrail. It's your API audit log. GuardDuty may detect the suspicious activity, but CloudTrail shows the detailed investigation trail.

---

## Q165. [Difficulty: Medium] [Domain: Cloud Concepts]

A manufacturing company currently runs all IT operations in a private on-premises data center. They want to start using AWS for new development projects while keeping their legacy ERP system on-premises. The two environments need to communicate securely.

Which cloud deployment model does this describe?

A. Public cloud
B. Private cloud
C. Hybrid cloud
D. Community cloud

**Correct Answer:** C

**Explanation:** A hybrid cloud deployment model uses both on-premises (private) infrastructure and public cloud (AWS) resources that communicate with each other. The company keeps legacy workloads on-premises while running new projects in AWS. Public cloud means everything is in the cloud. Private cloud runs entirely on-premises. Community cloud is shared by multiple organizations with common concerns.

**Exam Tip:** On-premises + AWS (connected) = Hybrid cloud. AWS services that enable hybrid: Direct Connect, VPN, Storage Gateway, Outposts.

---

## Q166. [Difficulty: Tough] [Domain: Cloud Technology and Services]

An e-commerce company has a monolithic application deployed on a single large EC2 instance. During Black Friday, the instance can't handle the traffic and the entire application goes down. The CTO wants to redesign the architecture so that individual components can scale independently and a failure in one component doesn't bring down the entire application.

Which architectural approach should they adopt?

A. Vertical scaling — upgrade to a larger EC2 instance type
B. Microservices architecture with decoupled components using SQS/SNS
C. Deploy the monolith on a Dedicated Host for better performance
D. Use S3 to host the entire application as a static website

**Correct Answer:** B

**Explanation:** A microservices architecture breaks the monolith into small, independent services that can be scaled, deployed, and updated independently. Using SQS/SNS decouples the components so a failure in one service doesn't cascade to others. Vertical scaling has limits and doesn't address the single point of failure. A Dedicated Host doesn't help scaling. S3 static hosting can't run a dynamic e-commerce application.

**Exam Tip:** "Scale independently" + "failure isolation" = microservices + decoupling (SQS/SNS). This is a fundamental cloud architecture principle.

---

## Q167. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to define their entire AWS infrastructure — VPCs, EC2 instances, RDS databases, IAM roles, and S3 buckets — in code that can be version-controlled, reviewed, and repeatedly deployed across multiple environments (dev, staging, production).

Which AWS service enables this?

A. AWS Elastic Beanstalk
B. AWS CloudFormation
C. AWS Systems Manager
D. AWS CodeDeploy

**Correct Answer:** B

**Explanation:** AWS CloudFormation is an Infrastructure as Code (IaC) service that lets you define AWS resources in JSON or YAML templates. Templates can be version-controlled in Git, reviewed in pull requests, and used to create identical stacks across multiple environments. Elastic Beanstalk is PaaS for applications. Systems Manager manages operational tasks. CodeDeploy automates application deployment, not infrastructure provisioning.

**Exam Tip:** "Infrastructure as Code" + "version controlled" + "repeatable across environments" = CloudFormation.

---

## Q168. [Difficulty: Tough] [Domain: Security and Compliance]

A company's security policy states that all data stored in Amazon S3 must be encrypted at rest, and the company must control the encryption key rotation schedule. They also need to audit when encryption keys are used.

Which encryption approach meets ALL these requirements?

A. S3 Server-Side Encryption with Amazon S3 managed keys (SSE-S3)
B. S3 Server-Side Encryption with AWS KMS customer managed keys (SSE-KMS)
C. Client-side encryption with application-managed keys
D. S3 Server-Side Encryption with customer-provided keys (SSE-C)

**Correct Answer:** B

**Explanation:** SSE-KMS with customer managed keys (CMKs) provides encryption at rest, allows the customer to control key rotation schedules, and logs all key usage in CloudTrail for auditing. SSE-S3 uses Amazon-managed keys — you don't control rotation or get detailed key usage audit logs. SSE-C requires customers to manage and provide keys with every request (no audit in KMS). Client-side encryption requires the customer to manage keys entirely.

**Exam Tip:** Customer-controlled key rotation + key usage auditing = KMS customer managed keys (SSE-KMS). "Control the key" + "audit key usage" = KMS.

---

## Q169. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A news website has articles that are read millions of times but updated infrequently. The articles are stored in Amazon RDS. During breaking news events, the database becomes overwhelmed with read traffic and the website slows down significantly.

Which approach would MOST effectively address the read performance issue?

A. Switch from RDS to Amazon Redshift
B. Upgrade to a larger RDS instance type
C. Add Amazon CloudFront in front of the web application
D. Create RDS read replicas

**Correct Answer:** C

**Explanation:** For static or infrequently changing content accessed by millions of users, CloudFront is the best solution. It caches content at edge locations, serving most requests without hitting the database at all. Read replicas help but still require trips to the database. Upgrading the instance has limits. Redshift is for analytics, not web serving. CloudFront dramatically reduces origin load for cacheable content.

**Exam Tip:** Content read millions of times + rarely changes = CDN (CloudFront). Read replicas help but CloudFront prevents traffic from reaching the database entirely.

---

## Q170. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A company runs 50 EC2 instances 24/7 for their production application. The workload has been stable for 2 years and is expected to continue for at least 3 more years. They are currently using On-Demand pricing and spending $200,000/month. The CFO requests the maximum possible cost reduction.

Which purchasing option provides the GREATEST savings?

A. 1-year Standard Reserved Instances with No Upfront payment
B. 3-year Standard Reserved Instances with All Upfront payment
C. Spot Instances
D. 1-year Compute Savings Plan

**Correct Answer:** B

**Explanation:** For stable, long-term, 24/7 workloads, 3-year Standard Reserved Instances with All Upfront payment provides the maximum discount (up to 72%). Longer commitment + full upfront payment = biggest discount. 1-year No Upfront gives the smallest RI discount. Spot Instances can be interrupted, which is unacceptable for production. 1-year Savings Plans offer less savings than 3-year RIs.

**Exam Tip:** Maximum savings for steady-state workloads = 3-year + All Upfront + Standard RI. The formula: longer term + more upfront $$$ = bigger discount.

---

## Q171. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company stores application logs from 20 EC2 instances in Amazon S3. They want to query these logs using SQL without setting up any database servers or loading the data into a separate database.

Which AWS service should they use?

A. Amazon RDS
B. Amazon Athena
C. Amazon Redshift
D. AWS Glue

**Correct Answer:** B

**Explanation:** Amazon Athena is a serverless query service that lets you analyze data directly in S3 using standard SQL. No infrastructure to set up, no data loading required — just point Athena at the S3 bucket and start querying. RDS would require setting up a database and loading data. Redshift is a data warehouse that also requires setup. Glue is an ETL service, not a query tool.

**Exam Tip:** "Query S3 data with SQL" + "no infrastructure" = Athena. It's serverless and pay-per-query.

---

## Q172. [Difficulty: Medium] [Domain: Security and Compliance]

A company has 200 developers who each need an AWS account for experimentation. The security team wants to ensure that no developer account can launch EC2 instances larger than t3.medium or access any services in the ap-southeast-1 Region.

Which AWS feature should they use to enforce these restrictions?

A. IAM policies in each account
B. Service Control Policies (SCPs) in AWS Organizations
C. Security Groups
D. AWS Config rules

**Correct Answer:** B

**Explanation:** Service Control Policies (SCPs) in AWS Organizations set the maximum permissions for member accounts. SCPs can restrict which instance types can be launched and which Regions can be used — across all users and roles in the member accounts. Individual IAM policies would need to be managed in all 200 accounts. Security Groups control network traffic. Config rules detect but don't prevent non-compliance.

**Exam Tip:** "Restrict what entire accounts can do" = SCPs. "Restrict what users/roles can do" = IAM policies. SCPs are guardrails for Organizations.

---

## Q173. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A global financial company needs to deploy a critical application that must remain available even if an entire AWS Region becomes unavailable. The application data must be replicated across Regions in real-time. Recovery Time Objective (RTO) is under 5 minutes.

Which architecture pattern meets these requirements?

A. Multi-AZ deployment within a single Region
B. Pilot Light in a secondary Region
C. Multi-Region Active/Active with Route 53 health checks
D. Daily S3 cross-Region backup and restore

**Correct Answer:** C

**Explanation:** A Multi-Region Active/Active architecture runs the application in multiple Regions simultaneously. Route 53 health checks detect Regional failure and route traffic to healthy Regions within seconds. Multi-AZ only protects against AZ failures, not Regional outages. Pilot Light requires scale-up time (minutes to hours). Backup/restore has the longest recovery time (hours). Active/Active achieves the sub-5-minute RTO.

**Exam Tip:** Region-level failure + very low RTO = Multi-Region Active/Active. This is the most resilient (and most expensive) DR strategy.

---

## Q174. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A research lab generates 10 TB of experiment data per month. They need to store it for 10 years for regulatory purposes but will rarely access it — perhaps once or twice during the entire retention period. They need the lowest possible storage cost.

Which S3 storage class should they use?

A. S3 Standard
B. S3 Standard-IA
C. S3 Glacier Flexible Retrieval
D. S3 Glacier Deep Archive

**Correct Answer:** D

**Explanation:** S3 Glacier Deep Archive is the lowest-cost storage class in AWS, designed for data that is retained for 7-10+ years and rarely accessed. Retrieval takes 12-48 hours, which is acceptable since access is extremely rare. Standard and Standard-IA are for more frequently accessed data and cost significantly more. Glacier Flexible Retrieval is cheaper than Standard but more expensive than Deep Archive.

**Exam Tip:** Cheapest storage + rarely/never accessed + long retention = Glacier Deep Archive. If retrieval time of 12-48 hours is acceptable, always choose Deep Archive.

---

## Q175. [Difficulty: Tough] [Domain: Security and Compliance]

A company discovers that an IAM user named "dev-john" has been performing suspicious API calls at 3 AM, including attempting to access S3 buckets they don't normally use and trying to escalate their own IAM permissions. The security team wants an automated service that can detect this kind of anomalous behavior.

Which AWS service is BEST suited for detecting this type of threat?

A. AWS CloudTrail
B. Amazon Inspector
C. Amazon GuardDuty
D. AWS Config

**Correct Answer:** C

**Explanation:** Amazon GuardDuty uses machine learning to analyze CloudTrail logs, VPC Flow Logs, and DNS logs to detect anomalous and potentially malicious activity. It can identify unusual API calls, privilege escalation attempts, and compromised credentials. CloudTrail records the API calls but doesn't analyze them for threats. Inspector scans for vulnerabilities, not behavioral anomalies. Config tracks configuration changes.

**Exam Tip:** "Anomalous behavior" + "suspicious activity" + "threat detection" = GuardDuty. It uses ML to find threats that humans would miss.

---

## Q176. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A mobile gaming company needs a database that can handle millions of read and write requests per second with consistent single-digit millisecond latency. The data model involves player profiles with simple key-based lookups — no complex SQL joins needed. The team has no database administrators.

Which database should they choose?

A. Amazon RDS for MySQL
B. Amazon Aurora
C. Amazon DynamoDB
D. Amazon Redshift

**Correct Answer:** C

**Explanation:** DynamoDB is a serverless NoSQL database providing consistent single-digit millisecond performance at any scale. Its key-value model perfectly fits player profile lookups. Being serverless, it requires no database administrators for patching, scaling, or management. RDS and Aurora are relational databases with higher management overhead and aren't optimized for simple key-value access at extreme scale. Redshift is a data warehouse.

**Exam Tip:** Millions of requests + millisecond latency + simple key-value lookups + no DBAs = DynamoDB. It's the go-to for high-scale, simple-access-pattern workloads.

---

## Q177. [Difficulty: Medium] [Domain: Cloud Concepts]

A company currently maintains an on-premises data center with 100 physical servers. Most servers are idle on weekends and holidays, yet the company pays for electricity, cooling, and maintenance 24/7. They are evaluating AWS to address this inefficiency.

Which cloud benefit MOST directly addresses this problem?

A. High availability
B. Elasticity — stop paying for unused resources
C. Global infrastructure
D. Security

**Correct Answer:** B

**Explanation:** Elasticity means you can scale resources up when needed and scale down (or turn off) when not needed. In the cloud, you stop paying for resources when they're not in use — unlike on-premises where costs are fixed regardless of utilization. High availability is about uptime. Global infrastructure is about geographic reach. Security is about data protection.

**Exam Tip:** "Paying for resources when idle" = waste that cloud elasticity solves. In the cloud, you can turn off resources on weekends and stop paying.

---

## Q178. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company has a three-tier web application (web, application, database). They want traffic to be automatically distributed across multiple web server EC2 instances. If one instance fails health checks, traffic should stop being sent to it. The application serves HTTPS traffic and needs to route requests based on URL paths (/api/* vs /static/*).

Which type of Elastic Load Balancer should they use?

A. Classic Load Balancer
B. Network Load Balancer
C. Application Load Balancer
D. Gateway Load Balancer

**Correct Answer:** C

**Explanation:** The Application Load Balancer (ALB) operates at Layer 7 (HTTP/HTTPS) and supports path-based routing, allowing requests to be routed to different target groups based on URL path (/api/* to API servers, /static/* to static content servers). ALB also supports health checks and automatically stops routing to unhealthy instances. NLB operates at Layer 4 (TCP/UDP) without path-based routing. CLB is legacy. Gateway Load Balancer is for third-party virtual appliances.

**Exam Tip:** Path-based routing + HTTPS + health checks = Application Load Balancer. URL/host-based routing = ALB. Ultra-low latency TCP = NLB.

---

## Q179. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A company's production system went down at 2 AM on a Saturday. The engineering team needs to contact AWS technical support immediately and get a response within 1 hour. Which is the MINIMUM Support plan that meets this requirement?

A. Basic
B. Developer
C. Business
D. Enterprise

**Correct Answer:** C

**Explanation:** The Business Support plan provides 24/7 access to Cloud Support Engineers via phone, email, and chat with a response time of less than 1 hour for production system down cases. Basic has no technical support. Developer has email-only support during business hours with a 12-hour response for system impaired issues. Enterprise offers even faster response but is more expensive than necessary here.

**Exam Tip:** 24/7 phone support + 1-hour response for production down = minimum Business plan. Developer is business hours only with no phone support.

---

## Q180. [Difficulty: Tough] [Domain: Cloud Technology and Services]

An IoT company has 100,000 sensors sending temperature readings every 5 seconds. They need to ingest, process, and store this data in near real-time. The processed data must be immediately available in Amazon S3 for analytics dashboards. They want minimum operational overhead.

Which combination of services provides the simplest ingestion-to-S3 pipeline?

A. Amazon SQS → AWS Lambda → Amazon S3
B. Amazon Kinesis Data Firehose → Amazon S3
C. Amazon EC2 with custom ingestion → Amazon S3
D. Amazon SNS → Amazon SQS → Amazon S3

**Correct Answer:** B

**Explanation:** Amazon Kinesis Data Firehose is the easiest way to capture, transform, and deliver streaming data to S3. It's fully managed, automatically scales to handle the throughput, and requires no custom code for the ingestion-to-S3 pipeline. SQS + Lambda would work but requires more configuration. Custom EC2 adds significant operational overhead. SNS → SQS doesn't deliver directly to S3.

**Exam Tip:** "Streaming data → S3 with minimum overhead" = Kinesis Data Firehose. It's the managed delivery stream for loading data into S3, Redshift, or Elasticsearch.

---

## Q181. [Difficulty: Medium] [Domain: Security and Compliance]

A developer needs to store database passwords and API keys used by their Lambda function. The secrets should be encrypted, rotated automatically, and retrievable programmatically at runtime.

Which AWS service should they use?

A. AWS Systems Manager Parameter Store
B. AWS Secrets Manager
C. AWS KMS
D. Amazon S3 with encryption

**Correct Answer:** B

**Explanation:** AWS Secrets Manager is designed specifically for storing, rotating, and managing secrets like database credentials and API keys. It supports automatic rotation, encryption with KMS, and programmatic retrieval via SDK. Parameter Store can also store secrets but doesn't have built-in automatic rotation. KMS manages encryption keys, not secrets. S3 is object storage, not a secret management tool.

**Exam Tip:** "Automatic secret rotation" = Secrets Manager. "Store config values/secrets without rotation" = Parameter Store. Both encrypt with KMS, but rotation differentiates them.

---

## Q182. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company has data in Amazon RDS, Amazon S3, and Amazon DynamoDB that needs to be backed up daily. They want a centralized backup solution with a single dashboard to manage backup policies, schedules, and retention across all these services.

Which AWS service should they use?

A. Amazon S3 Cross-Region Replication
B. AWS Backup
C. RDS automated backups
D. AWS Storage Gateway

**Correct Answer:** B

**Explanation:** AWS Backup provides a centralized, fully managed service to automate and manage backups across AWS services including RDS, S3, DynamoDB, EBS, EFS, and more. It offers a single console for creating backup policies, scheduling, and managing retention. S3 CRR only replicates S3 data. RDS automated backups only cover RDS. Storage Gateway is for hybrid storage.

**Exam Tip:** "Centralized backup across multiple AWS services" = AWS Backup. One dashboard, one policy, multiple services.

---

## Q183. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company is migrating an Oracle database to PostgreSQL on AWS. The source and target database engines are different. They need a service that can convert the database schema and a separate service to migrate the actual data with minimal downtime.

Which TWO AWS services should they use? (Choose TWO)

A. AWS Schema Conversion Tool (SCT) for schema conversion
B. AWS Database Migration Service (DMS) for data migration
C. Amazon Redshift for schema conversion
D. AWS Glue for data migration
E. AWS DataSync for data migration

**Correct Answer:** A, B

**Explanation:** AWS SCT converts database schemas from one engine to another (Oracle to PostgreSQL). AWS DMS then migrates the actual data with continuous replication for minimal downtime. DMS supports heterogeneous migrations when paired with SCT. Redshift is a data warehouse. Glue is ETL for analytics. DataSync is for file/object storage migration, not databases.

**Exam Tip:** Different database engines (heterogeneous migration) = SCT for schema + DMS for data. Same engine (homogeneous) = DMS alone is sufficient.

---

## Q184. [Difficulty: Medium] [Domain: Cloud Concepts]

A company is evaluating the total cost of running their infrastructure on-premises versus in AWS. They need to factor in server hardware, data center space, electricity, cooling, and staffing costs. Which concept describes this complete cost analysis?

A. Return on Investment (ROI)
B. Total Cost of Ownership (TCO)
C. Capital Expenditure (CapEx)
D. Operating Expenditure (OpEx)

**Correct Answer:** B

**Explanation:** Total Cost of Ownership (TCO) encompasses all direct and indirect costs of owning and operating infrastructure — hardware, software, facilities, power, cooling, staffing, and maintenance. TCO analysis helps compare on-premises costs versus AWS cloud costs. ROI measures the return from an investment. CapEx and OpEx are payment models, not complete cost analysis frameworks.

**Exam Tip:** "Complete cost comparison including hidden costs" = TCO. AWS Pricing Calculator and Migration Evaluator help estimate TCO.

---

## Q185. [Difficulty: Tough] [Domain: Security and Compliance]

A company uses AWS Organizations with multiple accounts. They require that all S3 buckets across every account have encryption enabled and that no account can disable CloudTrail logging. The security team wants to prevent these configurations from being changed, not just detect violations after they happen.

Which approach should they implement?

A. AWS Config rules to detect non-compliant resources
B. Preventive guardrails using Service Control Policies (SCPs)
C. Amazon GuardDuty to detect security threats
D. CloudWatch Alarms on CloudTrail events

**Correct Answer:** B

**Explanation:** Preventive guardrails using SCPs can proactively block specific actions (like disabling CloudTrail or removing S3 encryption). SCPs prevent the action from happening in the first place, unlike detective controls that alert after the fact. Config rules detect violations but don't prevent them. GuardDuty detects threats. CloudWatch Alarms react after events occur — they don't prevent them.

**Exam Tip:** "Prevent" = SCPs (preventive guardrails). "Detect" = Config rules, GuardDuty, CloudWatch (detective controls). The question keyword "prevent" vs "detect" determines the answer.

---

## Q186. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A small business wants to launch a simple WordPress blog on AWS. They don't have any cloud experience and want the simplest, most affordable solution with a fixed monthly price that includes compute, storage, and a static IP.

Which AWS service is MOST appropriate?

A. Amazon EC2
B. AWS Elastic Beanstalk
C. Amazon Lightsail
D. AWS Lambda

**Correct Answer:** C

**Explanation:** Amazon Lightsail is designed for simple workloads like WordPress blogs. It provides pre-configured blueprints (including WordPress), fixed monthly pricing that bundles compute, storage, and data transfer, and a simplified management console. EC2 provides more control but is more complex. Elastic Beanstalk is PaaS for developers. Lambda is for event-driven functions, not hosting a CMS.

**Exam Tip:** "Simple application" + "no cloud experience" + "fixed monthly pricing" = Lightsail. It's AWS's simplified VPS offering.

---

## Q187. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A ride-sharing company needs to send real-time notifications to drivers when a new ride request comes in. The notification must reach ALL available drivers in the area simultaneously so the first one to accept gets the ride. They also need to send an email receipt to the passenger after the ride.

Which combination of AWS services handles BOTH requirements?

A. Amazon SQS for driver notifications and Amazon SES for email receipts
B. Amazon SNS for driver notifications and Amazon SES for email receipts
C. Amazon EventBridge for both notifications and email
D. Amazon Kinesis for driver notifications and Amazon SNS for email receipts

**Correct Answer:** B

**Explanation:** Amazon SNS (pub/sub) is ideal for sending notifications to all subscribed drivers simultaneously — push-based, fan-out pattern. Amazon SES handles transactional email sending for receipts. SQS is a queue (pull-based) and doesn't broadcast to all consumers simultaneously. EventBridge is an event bus, not ideal for push notifications. Kinesis is for data streaming.

**Exam Tip:** "Notify ALL subscribers simultaneously" = SNS (fan-out). "Send transactional email" = SES. "Queue messages for one consumer" = SQS.

---

## Q188. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A company has tagged all its AWS resources with "Environment: Production" and "Environment: Development" tags. They want to track and compare costs between their production and development environments.

Which AWS feature enables this cost breakdown?

A. AWS Budgets
B. Cost allocation tags
C. AWS Pricing Calculator
D. AWS Free Tier

**Correct Answer:** B

**Explanation:** Cost allocation tags allow you to categorize and track AWS costs by tags applied to resources. By activating the "Environment" tag as a cost allocation tag, the company can filter and group costs in Cost Explorer and Cost and Usage Reports by Production vs Development. Budgets sets alerts. Pricing Calculator estimates future costs. Free Tier is a pricing benefit.

**Exam Tip:** "Track costs by project/team/environment" = cost allocation tags. Tags must be activated in the Billing console to appear in cost reports.

---

## Q189. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A pharmaceutical company must ensure that critical experiment data stored in Amazon S3 cannot be deleted or overwritten by anyone — including the root user — for a minimum of 5 years, to comply with regulatory requirements. The data must remain immutable once written.

Which S3 feature provides this level of protection?

A. S3 Versioning
B. S3 Object Lock in Compliance mode
C. S3 Lifecycle Policies
D. S3 Cross-Region Replication

**Correct Answer:** B

**Explanation:** S3 Object Lock in Compliance mode provides WORM (Write Once Read Many) protection. Once set, objects cannot be deleted or overwritten by anyone — including the root user — until the retention period expires. This meets regulatory requirements for data immutability. Versioning keeps multiple versions but doesn't prevent deletion. Governance mode allows users with special permissions to override. Lifecycle Policies manage transitions/expiry. CRR replicates but doesn't prevent deletion.

**Exam Tip:** "Nobody can delete, not even root" + "regulatory retention" = S3 Object Lock in Compliance mode. Governance mode allows privileged override; Compliance mode does not.

---

## Q190. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to set up a multi-account AWS environment with pre-configured security guardrails, centralized logging, and a standard account creation process. They want this environment to follow AWS best practices out of the box.

Which AWS service provides this capability?

A. AWS Organizations
B. AWS CloudFormation
C. AWS Control Tower
D. AWS Config

**Correct Answer:** C

**Explanation:** AWS Control Tower automates the setup of a well-architected multi-account environment (landing zone) with pre-configured guardrails, centralized logging via CloudTrail and Config, and an Account Factory for standardized account creation. Organizations provides the foundation but doesn't automate the full setup. CloudFormation is IaC but doesn't provide the opinionated best-practice setup. Config tracks configurations but doesn't set up environments.

**Exam Tip:** "Multi-account setup" + "best practices out of the box" + "guardrails" = Control Tower. It uses Organizations underneath but adds automation and governance.

---
