# Mixed Practice Questions — Medium Difficulty

---

## Q106. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company needs to run Docker containers on AWS without managing any underlying servers or clusters. Which AWS service should they use?

A. Amazon ECS with EC2 launch type
B. Amazon EKS
C. AWS Fargate
D. Amazon EC2

**Correct Answer:** C

**Explanation:** AWS Fargate is a serverless compute engine for containers that works with both Amazon ECS and Amazon EKS. It eliminates the need to provision and manage servers. ECS with EC2 launch type still requires managing EC2 instances. EKS requires managing the worker nodes. EC2 is a general compute service, not container-specific.

**Exam Tip:** Containers + no server management = Fargate. If they mention managing infrastructure, it's ECS on EC2 or EKS.

---

## Q107. [Difficulty: Medium] [Domain: Security and Compliance]

Under the AWS Shared Responsibility Model, which of the following is the customer's responsibility?

A. Physical security of data centers
B. Patching the hypervisor
C. Configuring security group rules
D. Maintaining the network infrastructure

**Correct Answer:** C

**Explanation:** Security group rules are firewall configurations that the customer must set up and manage. Physical security, hypervisor patching, and network infrastructure maintenance are all AWS responsibilities. Security groups control inbound and outbound traffic to EC2 instances and are always the customer's responsibility.

**Exam Tip:** Security groups and NACLs = always customer responsibility. Anything "of" the cloud = AWS. Anything "in" the cloud = customer.

---

## Q108. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which pricing model allows a customer to pay for compute capacity by the hour or second with no long-term commitment?

A. Reserved Instances
B. On-Demand Instances
C. Spot Instances
D. Dedicated Hosts

**Correct Answer:** B

**Explanation:** On-Demand Instances let you pay for compute capacity by the hour or second with no long-term commitment or upfront payment. Reserved Instances require a 1- or 3-year commitment. Spot Instances use spare capacity at a discount but can be interrupted. Dedicated Hosts are physical servers dedicated to your use and are the most expensive option.

**Exam Tip:** No commitment + pay as you go = On-Demand. Commitment + discount = Reserved. Interruptible + cheapest = Spot.

---

## Q109. [Difficulty: Medium] [Domain: Cloud Concepts]

A startup needs to quickly prototype a web application and wants AWS to handle the deployment, capacity provisioning, load balancing, and automatic scaling. Which service is most suitable?

A. Amazon EC2
B. AWS Lambda
C. AWS Elastic Beanstalk
D. Amazon Lightsail

**Correct Answer:** C

**Explanation:** AWS Elastic Beanstalk is a platform-as-a-service that automatically handles deployment, capacity provisioning, load balancing, and auto-scaling. You just upload your code. EC2 requires manual configuration of all these components. Lambda is for event-driven serverless functions. Lightsail is for simple applications with predictable pricing but offers less automation for scaling.

**Exam Tip:** "Upload code and let AWS handle the rest" = Elastic Beanstalk. You retain full control of the underlying resources.

---

## Q110. [Difficulty: Medium] [Domain: Cloud Technology and Services]

Which AWS service provides a fully managed relational database with support for MySQL, PostgreSQL, MariaDB, Oracle, and SQL Server?

A. Amazon DynamoDB
B. Amazon RDS
C. Amazon Redshift
D. Amazon Aurora

**Correct Answer:** B

**Explanation:** Amazon RDS (Relational Database Service) supports six database engines: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Amazon Aurora. DynamoDB is a NoSQL database. Redshift is a data warehouse service. Aurora is a specific database engine within RDS, not a multi-engine service itself.

**Exam Tip:** RDS = managed relational databases with multiple engine choices. DynamoDB = NoSQL/key-value. Redshift = data warehousing/analytics.

---

## Q111. [Difficulty: Medium] [Domain: Security and Compliance]

A company needs to encrypt data stored in Amazon S3. Which AWS service manages the encryption keys used to protect this data?

A. AWS Shield
B. AWS WAF
C. AWS KMS
D. AWS IAM

**Correct Answer:** C

**Explanation:** AWS Key Management Service (KMS) lets you create and manage cryptographic keys used to encrypt your data across AWS services, including S3. AWS Shield protects against DDoS attacks. AWS WAF is a web application firewall. IAM manages users, groups, and permissions but does not manage encryption keys.

**Exam Tip:** Encryption keys = KMS. DDoS protection = Shield. Web application firewall = WAF. Access control = IAM.

---

## Q112. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A company wants to compare the cost of running workloads on-premises versus in the AWS Cloud. Which AWS tool helps with this analysis?

A. AWS Budgets
B. AWS Pricing Calculator
C. AWS Migration Hub
D. AWS Cost Explorer

**Correct Answer:** B

**Explanation:** AWS Pricing Calculator allows you to estimate the cost of AWS services and compare them to your current on-premises costs to build a business case for migration. AWS Budgets sets spending alerts. AWS Migration Hub tracks migration progress. AWS Cost Explorer analyzes historical AWS spending.

**Exam Tip:** Estimate future AWS costs = Pricing Calculator. Analyze past AWS costs = Cost Explorer. Set spending alerts = Budgets.

---

## Q113. [Difficulty: Medium] [Domain: Cloud Technology and Services]

Which AWS service is a content delivery network (CDN) that caches content at edge locations to deliver data with low latency?

A. AWS Global Accelerator
B. Amazon CloudFront
C. Amazon Route 53
D. AWS Direct Connect

**Correct Answer:** B

**Explanation:** Amazon CloudFront is AWS's CDN service. It caches copies of content at edge locations worldwide to reduce latency for end users. Global Accelerator optimizes network paths but doesn't cache content. Route 53 is a DNS service. Direct Connect is a dedicated network connection from on-premises to AWS.

**Exam Tip:** CDN / edge caching / low latency content delivery = CloudFront. DNS resolution = Route 53.

---

## Q114. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service continuously monitors AWS accounts for malicious activity and unauthorized behavior using threat intelligence?

A. AWS Inspector
B. Amazon GuardDuty
C. AWS Config
D. AWS CloudTrail

**Correct Answer:** B

**Explanation:** Amazon GuardDuty is a threat detection service that continuously monitors for malicious activity and unauthorized behavior. It uses machine learning, anomaly detection, and integrated threat intelligence. Inspector assesses applications for vulnerabilities. Config tracks configuration changes. CloudTrail logs API calls.

**Exam Tip:** Threat detection + malicious activity = GuardDuty. Vulnerability assessment = Inspector. Configuration compliance = Config. API logging = CloudTrail.

---

## Q115. [Difficulty: Medium] [Domain: Cloud Concepts]

Which cloud computing model provides the highest level of flexibility and management control over IT resources?

A. Software as a Service (SaaS)
B. Platform as a Service (PaaS)
C. Infrastructure as a Service (IaaS)
D. Function as a Service (FaaS)

**Correct Answer:** C

**Explanation:** IaaS provides the highest level of flexibility and control. You manage the operating system, applications, and data while AWS manages the underlying infrastructure. PaaS manages more for you (runtime, OS). SaaS provides a complete product with the least control. FaaS is event-driven compute with no server management.

**Exam Tip:** Most control = IaaS (e.g., EC2). Least control = SaaS (e.g., Gmail). Middle ground = PaaS (e.g., Elastic Beanstalk).

---

## Q116. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company needs a managed service to orchestrate data pipelines that extract, transform, and load (ETL) data from multiple sources. Which AWS service should they use?

A. Amazon Kinesis
B. AWS Glue
C. Amazon Athena
D. Amazon QuickSight

**Correct Answer:** B

**Explanation:** AWS Glue is a fully managed ETL service that makes it easy to prepare and transform data for analytics. It provides a data catalog and can automatically generate ETL code. Kinesis handles real-time streaming data. Athena is for querying data in S3 using SQL. QuickSight is a business intelligence visualization tool.

**Exam Tip:** ETL / data preparation = Glue. Real-time streaming = Kinesis. Query S3 with SQL = Athena. Dashboards/visualization = QuickSight.

---

## Q117. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service provides a central location to view and manage compliance reports, such as SOC and PCI reports?

A. AWS Trusted Advisor
B. AWS Artifact
C. AWS Security Hub
D. AWS Config

**Correct Answer:** B

**Explanation:** AWS Artifact is a self-service portal that provides on-demand access to AWS compliance reports and select online agreements. You can download SOC reports, PCI reports, and other audit artifacts. Trusted Advisor provides best-practice recommendations. Security Hub aggregates security findings. Config tracks resource configurations.

**Exam Tip:** Compliance reports / audit documents / agreements = AWS Artifact. Best practice checks = Trusted Advisor.

---

## Q118. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which AWS Support plan is the minimum tier required to get 24/7 access to Cloud Support Engineers via phone, chat, and email?

A. Basic
B. Developer
C. Business
D. Enterprise

**Correct Answer:** C

**Explanation:** The Business Support plan is the minimum tier that provides 24/7 access to Cloud Support Engineers via phone, chat, and email. Basic provides no technical support. Developer provides business-hours email support only to Cloud Support Associates. Enterprise includes everything in Business plus a TAM.

**Exam Tip:** 24/7 phone/chat support starts at Business tier. Developer = email only during business hours. Basic = no technical support.

---

## Q119. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to deploy a simple website with a blog and needs a low-cost, easy-to-use virtual private server. Which AWS service is most appropriate?

A. Amazon EC2
B. AWS Elastic Beanstalk
C. Amazon Lightsail
D. AWS Lambda

**Correct Answer:** C

**Explanation:** Amazon Lightsail provides easy-to-use virtual private servers, storage, databases, and networking at a low, predictable monthly price. It is ideal for simple web applications, blogs, and small business websites. EC2 offers more control but is more complex. Elastic Beanstalk is for deploying applications with auto-scaling. Lambda is serverless and event-driven.

**Exam Tip:** Simple website + low cost + predictable pricing = Lightsail. Complex or enterprise workloads = EC2.

---

## Q120. [Difficulty: Medium] [Domain: Cloud Concepts]

Which of the following describes the ability of a system to remain operational even when some components fail?

A. Elasticity
B. Scalability
C. Fault tolerance
D. Agility

**Correct Answer:** C

**Explanation:** Fault tolerance is the ability of a system to continue operating properly in the event of a failure of one or more components. Elasticity is automatically scaling resources. Scalability is the ability to handle growth. Agility is the ability to quickly develop, test, and launch applications.

**Exam Tip:** System keeps running despite failures = fault tolerance. System grows/shrinks with demand = elasticity. System handles growth = scalability.

---

## Q121. [Difficulty: Medium] [Domain: Cloud Technology and Services]

Which AWS service enables you to create isolated virtual networks within the AWS Cloud and control your networking environment?

A. AWS Direct Connect
B. Amazon VPC
C. Amazon Route 53
D. AWS Transit Gateway

**Correct Answer:** B

**Explanation:** Amazon Virtual Private Cloud (VPC) lets you provision logically isolated sections of the AWS Cloud where you launch AWS resources in a virtual network you define. You control IP ranges, subnets, route tables, and gateways. Direct Connect is a dedicated physical connection. Route 53 is DNS. Transit Gateway connects multiple VPCs and on-premises networks.

**Exam Tip:** Isolated virtual network = VPC. Dedicated connection to AWS = Direct Connect. Connect multiple VPCs = Transit Gateway.

---

## Q122. [Difficulty: Medium] [Domain: Security and Compliance]

A company wants to enforce multi-factor authentication (MFA) for all IAM users in their AWS account. Under the Shared Responsibility Model, whose responsibility is this?

A. AWS
B. The customer
C. Shared between AWS and the customer
D. The third-party auditor

**Correct Answer:** B

**Explanation:** Enabling and enforcing MFA for IAM users is the customer's responsibility. AWS provides the MFA capability, but the customer must configure and enforce it through IAM policies. AWS is responsible for the security of the underlying infrastructure, not for how customers configure their accounts.

**Exam Tip:** Anything related to IAM configuration (users, groups, roles, policies, MFA) = customer responsibility. AWS provides the tools; you configure them.

---

## Q123. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which feature of AWS allows customers to use services across multiple accounts and receive a single combined invoice?

A. AWS Cost Explorer
B. AWS Budgets
C. Consolidated Billing in AWS Organizations
D. AWS Marketplace

**Correct Answer:** C

**Explanation:** Consolidated Billing is a feature of AWS Organizations that combines billing across multiple AWS accounts into a single invoice. It also enables sharing of volume pricing discounts and Reserved Instance benefits across accounts. Cost Explorer analyzes cost data. Budgets sets alerts. Marketplace is for purchasing third-party software.

**Exam Tip:** Single bill for multiple accounts = Consolidated Billing. Sharing RI/Savings Plans discounts across accounts also uses Consolidated Billing.

---

## Q124. [Difficulty: Medium] [Domain: Cloud Technology and Services]

Which AWS service should a company use to automatically distribute incoming application traffic across multiple targets, such as EC2 instances?

A. Amazon Route 53
B. Amazon CloudFront
C. Elastic Load Balancing (ELB)
D. AWS Auto Scaling

**Correct Answer:** C

**Explanation:** Elastic Load Balancing automatically distributes incoming application traffic across multiple targets such as EC2 instances, containers, and IP addresses. Route 53 handles DNS routing. CloudFront is a CDN. Auto Scaling adjusts the number of instances but does not distribute traffic.

**Exam Tip:** Distribute traffic across instances = ELB. Adjust the number of instances = Auto Scaling. They work together but serve different purposes.

---

## Q125. [Difficulty: Medium] [Domain: Cloud Concepts]

A company currently operates its own data center and is considering migrating to AWS. Which advantage of cloud computing allows the company to stop spending money on running and maintaining physical infrastructure?

A. Go global in minutes
B. Trade fixed expense for variable expense
C. Benefit from massive economies of scale
D. Stop guessing capacity

**Correct Answer:** B

**Explanation:** Trading fixed expense (capital expense for data centers) for variable expense means you only pay for the computing resources you actually consume. This eliminates the cost of running and maintaining physical infrastructure. Going global refers to deploying in multiple regions. Economies of scale refers to lower prices. Stop guessing capacity refers to elasticity.

**Exam Tip:** No more data center costs / pay only for what you use = trade fixed for variable expense. This is the most tested cloud advantage.

---
