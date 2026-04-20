# Domain 3: Cloud Technology and Services — Practice Questions

---

## Q21. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to run Docker containers on AWS without managing the underlying EC2 instances or server infrastructure. Which AWS service should they use?

A. Amazon ECS on EC2
B. Amazon EKS on EC2
C. AWS Fargate
D. AWS Elastic Beanstalk

**Correct Answer:** C

**Explanation:** AWS Fargate is a serverless compute engine for containers that works with both ECS and EKS. With Fargate, you don't need to provision or manage EC2 instances — AWS handles the infrastructure. ECS on EC2 and EKS on EC2 require you to manage the underlying instances. Elastic Beanstalk is a PaaS for deploying applications, not specifically for container orchestration without servers.

**Exam Tip:** "Containers without managing servers" = Fargate. "Containers on EC2" = ECS/EKS on EC2.

---

## Q22. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company needs to host a relational database that is compatible with MySQL, provides up to 5 times better performance than standard MySQL, and automatically replicates data across multiple Availability Zones. Which service should they use?

A. Amazon RDS for MySQL
B. Amazon Aurora
C. Amazon DynamoDB
D. Amazon Redshift

**Correct Answer:** B

**Explanation:** Amazon Aurora is an AWS-built relational database that is compatible with MySQL and PostgreSQL, offers up to 5x the throughput of standard MySQL, and stores 6 copies of data across 3 AZs automatically. RDS MySQL does support Multi-AZ but doesn't claim 5x performance. DynamoDB is NoSQL. Redshift is a data warehouse.

**Exam Tip:** Aurora = 5x MySQL / 3x PostgreSQL performance + 6 copies across 3 AZs. Still relational, still SQL.

---

## Q23. [Difficulty: Medium] [Domain: Cloud Technology and Services]

Which AWS service is a fully managed DNS web service that routes end users to applications by translating domain names to IP addresses?

A. Amazon CloudFront
B. Elastic Load Balancing
C. Amazon Route 53
D. Amazon API Gateway

**Correct Answer:** C

**Explanation:** Amazon Route 53 is a scalable DNS web service that translates domain names to IP addresses. It supports routing policies such as simple, weighted, latency-based, failover, and geolocation routing. CloudFront is a CDN. ELB distributes traffic to targets. API Gateway manages APIs.

**Exam Tip:** Route 53 = DNS. The name "53" refers to port 53, the standard DNS port.

---

## Q24. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to store files that need to be accessed simultaneously by multiple Amazon EC2 instances across different Availability Zones. Which storage service should they use?

A. Amazon S3
B. Amazon EBS
C. Amazon EFS
D. Amazon S3 Glacier

**Correct Answer:** C

**Explanation:** Amazon EFS (Elastic File System) provides a shared file system (NFS) that can be mounted by multiple EC2 instances across multiple AZs simultaneously. EBS is block storage attached to a single EC2 instance in a single AZ. S3 is object storage accessed via API, not mounted as a file system. Glacier is for archival.

**Exam Tip:** "Shared file system across multiple EC2 instances" = EFS. "Block storage for one EC2" = EBS.

---

## Q25. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company needs to transfer 80 TB of data from its on-premises data center to Amazon S3. The company has a 100 Mbps internet connection, and the transfer must be completed within one week. Which AWS service should they use?

A. AWS Direct Connect
B. AWS DataSync
C. Amazon S3 Transfer Acceleration
D. AWS Snowball Edge

**Correct Answer:** D

**Explanation:** At 100 Mbps, transferring 80 TB would take approximately 74 days over the internet — far exceeding the one-week deadline. AWS Snowball Edge is a physical device that can transfer up to 80 TB of data. It is shipped to the customer, loaded with data, and shipped back to AWS for upload to S3. Direct Connect takes weeks to establish. DataSync and S3 Transfer Acceleration still rely on network bandwidth.

**Exam Tip:** Large data + limited bandwidth + tight deadline = Snow Family (Snowball, Snowball Edge, Snowmobile).

---

## Q31. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company needs to run a memory-intensive in-memory database workload on Amazon EC2. Which EC2 instance family is BEST suited for this use case?

A. Compute optimized (C family)
B. General purpose (M family)
C. Memory optimized (R family)
D. Storage optimized (I family)

**Correct Answer:** C

**Explanation:** Memory optimized instances (R, X, and z families) are designed for workloads that process large data sets in memory, such as in-memory databases (e.g., SAP HANA, Redis). Compute optimized (C) is for CPU-intensive tasks. General purpose (M/T) is for balanced workloads. Storage optimized (I/D) is for high sequential read/write access to large data sets on local storage.

**Exam Tip:** In-memory databases or caching = Memory optimized (R). High-performance computing or batch = Compute optimized (C).

---

## Q32. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company has a workload that runs for 10 minutes once per day, processing images uploaded to Amazon S3. The workload is event-driven and requires no server management. Which compute option is MOST cost-effective?

A. Amazon EC2 On-Demand instance running 24/7
B. Amazon EC2 Reserved Instance
C. AWS Lambda triggered by S3 events
D. Amazon ECS on EC2 with Auto Scaling

**Correct Answer:** C

**Explanation:** AWS Lambda is ideal for event-driven, short-duration workloads. Lambda can be triggered directly by S3 events, runs only when invoked, and charges based on the number of requests and execution duration. Running an EC2 instance 24/7 for a 10-minute daily task is wasteful. Reserved Instances require long-term commitment. ECS on EC2 still requires managing instances.

**Exam Tip:** Short-duration + event-driven + no servers = Lambda. Long-running + steady-state = EC2.

---

## Q33. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company stores data that is rarely accessed but must be available within milliseconds when requested. Which Amazon S3 storage class should they use?

A. S3 Standard
B. S3 Standard-Infrequent Access (S3 Standard-IA)
C. S3 Glacier Instant Retrieval
D. S3 Glacier Deep Archive

**Correct Answer:** B

**Explanation:** S3 Standard-IA is designed for data that is accessed less frequently but requires rapid access (millisecond retrieval) when needed. S3 Standard is for frequently accessed data. S3 Glacier Instant Retrieval also offers millisecond access but is designed for data accessed once per quarter. S3 Glacier Deep Archive has retrieval times of 12-48 hours.

**Exam Tip:** Infrequent access + millisecond retrieval = S3 Standard-IA. Very rare access (once per quarter) + millisecond retrieval = Glacier Instant Retrieval.

---

## Q34. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company wants to automatically move S3 objects from S3 Standard to S3 Standard-IA after 30 days, then to S3 Glacier after 90 days, and delete them after 365 days. Which S3 feature enables this?

A. S3 Versioning
B. S3 Lifecycle policies
C. S3 Replication rules
D. S3 Intelligent-Tiering

**Correct Answer:** B

**Explanation:** S3 Lifecycle policies allow you to define rules that automatically transition objects between storage classes or expire (delete) them after a specified number of days. Versioning keeps multiple versions of objects. Replication copies objects to another bucket/Region. Intelligent-Tiering automatically moves objects between tiers based on access patterns but does not handle expiration based on fixed time rules.

**Exam Tip:** "Automatically move objects between storage classes based on age" = S3 Lifecycle policies.

---

## Q35. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company needs high-performance block storage for an Amazon EC2 instance running a transactional database. The storage must persist independently of the EC2 instance lifecycle. Which service should they use?

A. Amazon S3
B. Amazon EBS
C. Amazon EFS
D. Instance store

**Correct Answer:** B

**Explanation:** Amazon EBS (Elastic Block Store) provides persistent block storage for EC2 instances. EBS volumes persist independently of the instance lifecycle and are suitable for transactional databases. Instance store provides temporary block storage that is lost when the instance stops. S3 is object storage. EFS is a shared file system (NFS).

**Exam Tip:** Persistent block storage = EBS. Temporary block storage = Instance store. Shared file system = EFS.

---

## Q36. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company runs a production database on Amazon RDS and needs to improve read performance for reporting queries WITHOUT affecting the primary database. Which feature should they use?

A. RDS Multi-AZ deployment
B. RDS Read Replicas
C. Amazon ElastiCache
D. RDS automated backups

**Correct Answer:** B

**Explanation:** RDS Read Replicas create asynchronous copies of the primary database that can serve read traffic, offloading reporting and analytics queries from the primary database. Multi-AZ provides high availability through a standby instance but does not serve read traffic. ElastiCache provides in-memory caching but is a separate service. Automated backups are for point-in-time recovery.

**Exam Tip:** Multi-AZ = high availability (failover). Read Replicas = read scalability (offload reads). Know the difference!

---

## Q37. [Difficulty: Medium] [Domain: Cloud Technology and Services]

Which of the following is a key feature of Amazon DynamoDB?

A. It is a relational database that supports SQL joins
B. It is a serverless NoSQL database with single-digit millisecond latency
C. It requires you to provision and manage EC2 instances
D. It only supports document data models

**Correct Answer:** B

**Explanation:** DynamoDB is a fully managed, serverless NoSQL database that delivers single-digit millisecond performance at any scale. It supports both key-value and document data models. It does not support SQL joins (it's NoSQL). You do not manage any infrastructure. It is not limited to document models only.

**Exam Tip:** DynamoDB = serverless + NoSQL + key-value and document + single-digit ms latency + auto-scaling.

---

## Q38. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company needs a relational database with automatic storage scaling up to 128 TB, continuous backups to Amazon S3, and the ability to create up to 15 read replicas with sub-10ms replica lag. Which service meets these requirements?

A. Amazon RDS for MySQL
B. Amazon Aurora
C. Amazon DynamoDB
D. Amazon Redshift

**Correct Answer:** B

**Explanation:** Amazon Aurora automatically grows storage in 10 GB increments up to 128 TB, continuously backs up data to S3, and supports up to 15 Aurora Replicas with typical replica lag under 10 ms. Standard RDS MySQL supports only up to 5 read replicas with higher lag. DynamoDB is NoSQL. Redshift is a data warehouse optimized for analytics, not transactional workloads.

**Exam Tip:** Aurora = auto-scaling storage up to 128 TB + 15 replicas + sub-10ms lag + continuous backup to S3.

---

## Q39. [Difficulty: Medium] [Domain: Cloud Technology and Services]

In an Amazon VPC, which component allows resources in a public subnet to communicate with the internet?

A. NAT Gateway
B. Internet Gateway
C. Virtual Private Gateway
D. VPC Peering

**Correct Answer:** B

**Explanation:** An Internet Gateway (IGW) enables communication between resources in a VPC and the internet. It is attached to the VPC and allows public subnets to send and receive internet traffic. A NAT Gateway allows private subnet resources to access the internet (outbound only). A Virtual Private Gateway connects a VPC to an on-premises network via VPN. VPC Peering connects two VPCs.

**Exam Tip:** Public subnet → Internet = Internet Gateway. Private subnet → Internet (outbound only) = NAT Gateway.

---

## Q40. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company has Amazon EC2 instances in a private subnet that need to download software updates from the internet but must NOT be accessible from the internet. Which component should be added?

A. Internet Gateway
B. NAT Gateway in a public subnet
C. Virtual Private Gateway
D. VPC endpoint

**Correct Answer:** B

**Explanation:** A NAT Gateway (placed in a public subnet) allows instances in a private subnet to initiate outbound connections to the internet (for updates, patches, etc.) while preventing unsolicited inbound connections from the internet. An Internet Gateway alone would make the instances publicly accessible. A Virtual Private Gateway is for VPN connections. A VPC endpoint is for private connections to AWS services.

**Exam Tip:** Private subnet needs outbound internet = NAT Gateway in public subnet. NAT = outbound only, no inbound.

---

## Q41. [Difficulty: Tough] [Domain: Cloud Technology and Services]

Which of the following correctly describes the differences between Security Groups and Network ACLs in a VPC?

A. Security Groups are stateless; Network ACLs are stateful
B. Security Groups operate at the instance level and are stateful; Network ACLs operate at the subnet level and are stateless
C. Both Security Groups and Network ACLs are stateful
D. Security Groups can only allow traffic; Network ACLs can only deny traffic

**Correct Answer:** B

**Explanation:** Security Groups are stateful firewalls that operate at the instance (ENI) level — return traffic is automatically allowed. Network ACLs are stateless firewalls that operate at the subnet level — you must explicitly allow both inbound and outbound traffic. Security Groups only have allow rules. Network ACLs have both allow and deny rules.

**Exam Tip:** Security Groups = stateful + instance level + allow rules only. NACLs = stateless + subnet level + allow AND deny rules.

---

## Q42. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to deliver its website content to users globally with low latency by caching content at edge locations. Which AWS service should they use?

A. Amazon Route 53
B. Amazon CloudFront
C. AWS Global Accelerator
D. Elastic Load Balancing

**Correct Answer:** B

**Explanation:** Amazon CloudFront is a Content Delivery Network (CDN) that caches content at edge locations around the world to deliver it to users with low latency. Route 53 is a DNS service. Global Accelerator improves application availability and performance using the AWS global network but does not cache content. ELB distributes traffic within a Region.

**Exam Tip:** "Edge locations" + "caching" + "low latency content delivery" = CloudFront (CDN).

---

## Q43. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company operates in multiple AWS Regions and wants to route users to the Region with the lowest latency. Which Route 53 routing policy should they use?

A. Simple routing
B. Weighted routing
C. Latency-based routing
D. Geolocation routing

**Correct Answer:** C

**Explanation:** Latency-based routing directs users to the AWS Region that provides the lowest latency based on actual network measurements. Simple routing returns a single resource. Weighted routing distributes traffic based on assigned weights. Geolocation routing routes based on the user's geographic location, not latency.

**Exam Tip:** Lowest latency = Latency-based routing. Specific country/region → specific endpoint = Geolocation routing.

---

## Q44. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company needs a load balancer that operates at the application layer (Layer 7) and supports path-based routing to route requests to different target groups based on the URL path. Which ELB type should they use?

A. Classic Load Balancer
B. Application Load Balancer (ALB)
C. Network Load Balancer (NLB)
D. Gateway Load Balancer (GWLB)

**Correct Answer:** B

**Explanation:** Application Load Balancer (ALB) operates at Layer 7 (HTTP/HTTPS) and supports advanced routing features including path-based routing, host-based routing, and HTTP header-based routing. Network Load Balancer (NLB) operates at Layer 4 (TCP/UDP) for ultra-low latency. Classic Load Balancer is legacy. Gateway Load Balancer is for deploying third-party virtual appliances.

**Exam Tip:** Layer 7 / HTTP / path-based routing = ALB. Layer 4 / TCP / ultra-low latency = NLB.

---

## Q45. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to run and manage Docker containers on AWS and needs full control over container orchestration, task placement, and cluster management. Which service should they use?

A. AWS Lambda
B. Amazon ECS
C. AWS Fargate
D. AWS Elastic Beanstalk

**Correct Answer:** B

**Explanation:** Amazon ECS (Elastic Container Service) is a fully managed container orchestration service that lets you run Docker containers. ECS provides deep AWS integration and control over cluster management, task definitions, and service scheduling. Lambda is serverless functions, not containers. Fargate is a launch type that removes server management. Elastic Beanstalk is a PaaS.

**Exam Tip:** Container orchestration with AWS integration = ECS. Kubernetes-based orchestration = EKS. No server management = Fargate.

---

## Q46. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company has an existing Kubernetes-based application running on-premises and wants to migrate it to AWS while continuing to use Kubernetes APIs and tooling. Which service should they use?

A. Amazon ECS
B. Amazon EKS
C. AWS Fargate
D. AWS App Runner

**Correct Answer:** B

**Explanation:** Amazon EKS (Elastic Kubernetes Service) is a managed Kubernetes service that allows you to run Kubernetes on AWS without needing to install and operate your own Kubernetes control plane. It is fully compatible with existing Kubernetes APIs and tooling. ECS uses AWS-native orchestration, not Kubernetes. Fargate is a serverless compute engine. App Runner is for deploying containerized web apps without managing infrastructure.

**Exam Tip:** Existing Kubernetes workloads → EKS. New container workloads with AWS-native orchestration → ECS.

---

## Q47. [Difficulty: Medium] [Domain: Cloud Technology and Services]

Which AWS service allows you to define your cloud infrastructure as code using JSON or YAML templates and provision resources automatically?

A. AWS CodeDeploy
B. AWS CloudFormation
C. AWS Elastic Beanstalk
D. AWS OpsWorks

**Correct Answer:** B

**Explanation:** AWS CloudFormation lets you model and provision AWS resources using templates written in JSON or YAML. It treats infrastructure as code (IaC), enabling repeatable and automated deployments. CodeDeploy automates code deployments. Elastic Beanstalk is a PaaS that abstracts infrastructure. OpsWorks uses Chef/Puppet for configuration management.

**Exam Tip:** Infrastructure as Code (IaC) + JSON/YAML templates = CloudFormation.

---

## Q48. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company wants to ensure their application automatically adds more Amazon EC2 instances when CPU utilization exceeds 70% and removes instances when it drops below 30%. Which service provides this capability?

A. Elastic Load Balancing
B. Amazon EC2 Auto Scaling
C. AWS CloudFormation
D. Amazon CloudWatch

**Correct Answer:** B

**Explanation:** Amazon EC2 Auto Scaling automatically adjusts the number of EC2 instances based on conditions you define (such as CPU utilization thresholds). It uses scaling policies to add (scale out) or remove (scale in) instances. ELB distributes traffic but does not add/remove instances. CloudFormation provisions infrastructure but does not dynamically scale. CloudWatch monitors metrics and can trigger alarms but does not perform the scaling action itself.

**Exam Tip:** Auto Scaling = automatically add/remove instances. CloudWatch = monitor and alarm. They work together: CloudWatch alarms trigger Auto Scaling actions.

---

## Q49. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company needs to send the same notification message to multiple subscribers including email addresses, SMS numbers, and HTTP endpoints simultaneously. Which AWS service should they use?

A. Amazon SQS
B. Amazon SNS
C. Amazon EventBridge
D. Amazon MQ

**Correct Answer:** B

**Explanation:** Amazon SNS (Simple Notification Service) is a pub/sub messaging service that can send messages to multiple subscribers simultaneously via email, SMS, HTTP/HTTPS endpoints, Lambda functions, and SQS queues. SQS is a message queue (point-to-point). EventBridge is an event bus for event-driven architectures. Amazon MQ is a managed message broker.

**Exam Tip:** SNS = pub/sub, one-to-many (fan-out). SQS = queue, one-to-one (decoupling).

---

## Q50. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company has a microservices architecture where one service produces messages and another service processes them asynchronously. The processing service may be temporarily unavailable. Which service ensures messages are not lost?

A. Amazon SNS
B. Amazon SQS
C. Amazon Kinesis
D. AWS Step Functions

**Correct Answer:** B

**Explanation:** Amazon SQS (Simple Queue Service) is a fully managed message queue that decouples producers from consumers. Messages are stored in the queue until the consumer retrieves and processes them, ensuring no messages are lost even if the consumer is temporarily unavailable. SNS delivers messages immediately and does not store them. Kinesis is for real-time streaming data. Step Functions orchestrates workflows.

**Exam Tip:** Decoupling + message persistence + async processing = SQS. Real-time fan-out notifications = SNS.

---

## Q51. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company needs to migrate 50 petabytes of data from its on-premises data center to AWS. Which AWS Snow Family device is appropriate for this scale?

A. AWS Snowcone
B. AWS Snowball Edge
C. AWS Snowmobile
D. AWS DataSync

**Correct Answer:** C

**Explanation:** AWS Snowmobile is an exabyte-scale data transfer service — it is a 45-foot shipping container pulled by a truck, capable of transferring up to 100 PB per Snowmobile. Snowcone holds 8-14 TB. Snowball Edge holds up to 80 TB. DataSync transfers data over the network. For 50 PB, Snowmobile is the most practical option.

**Exam Tip:** Up to 14 TB = Snowcone. Up to 80 TB = Snowball Edge. Exabyte-scale (dozens of PB+) = Snowmobile.

---

## Q52. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company needs to understand WHO made an API call, WHAT action was performed, and WHEN the call was made on their AWS resources. Which service provides this information?

A. Amazon CloudWatch
B. AWS CloudTrail
C. AWS Config
D. Amazon EventBridge

**Correct Answer:** B

**Explanation:** AWS CloudTrail records API calls made in your AWS account, including the identity of the caller, the time of the call, the source IP, the action performed, and the resources affected. CloudWatch monitors metrics and logs (performance). Config tracks resource configuration changes over time. EventBridge routes events between services.

**Exam Tip:** WHO + WHAT + WHEN (API auditing) = CloudTrail. Performance metrics = CloudWatch. Configuration history = Config.

---

## Q53. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company needs to track how their AWS resource configurations change over time and evaluate them against compliance rules. Which service should they use?

A. AWS CloudTrail
B. Amazon CloudWatch
C. AWS Config
D. AWS Trusted Advisor

**Correct Answer:** C

**Explanation:** AWS Config continuously monitors and records your AWS resource configurations and allows you to evaluate them against desired configurations using Config Rules. It maintains a configuration history and can show how a resource was configured at any point in time. CloudTrail logs API calls. CloudWatch monitors performance. Trusted Advisor provides best practice recommendations.

**Exam Tip:** Resource configuration history + compliance rules = AWS Config. API call history = CloudTrail.

---

## Q54. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company needs a dedicated, private network connection between its on-premises data center and AWS that provides consistent, low-latency performance. Which service should they use?

A. AWS Site-to-Site VPN
B. AWS Direct Connect
C. AWS Transit Gateway
D. Amazon CloudFront

**Correct Answer:** B

**Explanation:** AWS Direct Connect provides a dedicated, private physical connection between your on-premises data center and AWS, offering consistent low-latency and high-throughput performance. It does not traverse the public internet. Site-to-Site VPN creates an encrypted tunnel over the public internet, which has variable latency. Transit Gateway connects VPCs and on-premises networks. CloudFront is a CDN.

**Exam Tip:** Dedicated + private + consistent latency = Direct Connect. Encrypted + over internet + quick setup = VPN.

---

## Q55. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company runs a web application that experiences unpredictable traffic spikes. They want to use a combination of services to automatically distribute incoming traffic AND scale the number of EC2 instances based on demand. Which TWO services should they use together?

A. Amazon CloudFront and AWS Lambda
B. Elastic Load Balancing and Amazon EC2 Auto Scaling
C. Amazon Route 53 and AWS CloudFormation
D. AWS Global Accelerator and Amazon ECS

**Correct Answer:** B

**Explanation:** Elastic Load Balancing (ELB) distributes incoming traffic across multiple EC2 instances, and Amazon EC2 Auto Scaling automatically adjusts the number of instances based on demand (scaling out during spikes and scaling in during lulls). Together, they handle both traffic distribution and capacity management. CloudFront caches content at edge locations. Route 53 is DNS. CloudFormation provisions infrastructure as code.

**Exam Tip:** ELB + Auto Scaling = classic combination for scalable, highly available architectures on EC2.
