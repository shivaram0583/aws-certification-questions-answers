# Domain 2: Security and Compliance — Practice Questions

---

## Q11. [Difficulty: Medium] [Domain: Security and Compliance]

Under the AWS Shared Responsibility Model, which of the following is the responsibility of the CUSTOMER?

A. Physical security of data centers
B. Patching the operating system on Amazon EC2 instances
C. Patching the underlying hypervisor
D. Managing the global network infrastructure

**Correct Answer:** B

**Explanation:** The customer is responsible for patching the OS on EC2 instances (IaaS model). AWS manages physical security, the hypervisor, and the global network. This is a key distinction — for managed services like RDS or Lambda, AWS handles the OS patching.

**Exam Tip:** EC2 OS patching = Customer. RDS OS patching = AWS. Always identify the service type.

---

## Q12. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service provides a centralized view of security alerts and compliance status across multiple AWS accounts?

A. Amazon GuardDuty
B. AWS Security Hub
C. AWS CloudTrail
D. Amazon Inspector

**Correct Answer:** B

**Explanation:** AWS Security Hub provides a centralized, comprehensive view of security findings from multiple AWS services (GuardDuty, Inspector, Macie, etc.) and partner tools. GuardDuty detects threats. CloudTrail logs API calls. Inspector scans for vulnerabilities.

**Exam Tip:** "Centralized security view" or "aggregate security findings" = Security Hub.

---

## Q13. [Difficulty: Tough] [Domain: Security and Compliance]

A company needs to apply permission guardrails across multiple AWS accounts within an AWS Organization. What should they use?

A. IAM policies
B. Service Control Policies (SCPs)
C. Resource-based policies
D. Access control lists

**Correct Answer:** B

**Explanation:** Service Control Policies (SCPs) are used within AWS Organizations to define maximum permissions for member accounts. SCPs restrict what services and actions accounts can use, acting as guardrails. IAM policies are per-account permissions. Resource-based policies are on specific resources. ACLs are for network or S3 access.

**Exam Tip:** SCPs restrict what an entire account CAN do. They don't grant permissions — they set boundaries.

---

## Q14. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service should be used to detect and respond to potential security threats using machine learning analysis of VPC Flow Logs, CloudTrail logs, and DNS logs?

A. AWS WAF
B. Amazon Inspector
C. Amazon GuardDuty
D. AWS Shield

**Correct Answer:** C

**Explanation:** Amazon GuardDuty is a threat detection service that uses machine learning to analyze VPC Flow Logs, CloudTrail management and data event logs, and DNS logs to detect threats. WAF protects against web exploits. Inspector scans for vulnerabilities. Shield protects against DDoS.

**Exam Tip:** GuardDuty = intelligent threat detection using ML on log data. Inspector = vulnerability scanning.

---

## Q15. [Difficulty: Medium] [Domain: Security and Compliance]

Which of the following is a best practice for securing the AWS root account? (Choose TWO)

A. Use the root account for daily administrative tasks
B. Enable Multi-Factor Authentication (MFA) on the root account
C. Share root account credentials with the IT team for emergency access
D. Create IAM users for daily tasks and limit root account usage
E. Delete the root account after creating IAM administrators

**Correct Answer:** B, D

**Explanation:** AWS best practices: enable MFA on the root account and do not use it for daily tasks — create IAM users instead. Never share credentials. The root account cannot be deleted. It should only be used for tasks that specifically require root access (like changing support plans or closing the account).

**Exam Tip:** Root account best practices: MFA + don't use it daily + don't share credentials.

---

## Q16. [Difficulty: Tough] [Domain: Security and Compliance]

Under the Shared Responsibility Model, for which AWS service does the CUSTOMER need to manage operating system patches?

A. Amazon RDS
B. AWS Lambda
C. Amazon EC2
D. Amazon DynamoDB

**Correct Answer:** C

**Explanation:** EC2 is Infrastructure as a Service (IaaS). The customer manages the guest OS, including patches and updates. For RDS, Lambda, and DynamoDB, AWS manages the underlying OS and runtime because they are managed/serverless services.

**Exam Tip:** IaaS (EC2) = customer patches OS. Managed/serverless (RDS, Lambda, DynamoDB) = AWS patches OS.

---

## Q17. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service provides access to AWS compliance reports and agreements, such as SOC reports and PCI DSS attestations?

A. AWS Trusted Advisor
B. AWS Artifact
C. AWS Config
D. AWS CloudTrail

**Correct Answer:** B

**Explanation:** AWS Artifact is a self-service portal for on-demand access to AWS compliance reports (SOC, PCI, ISO, etc.) and agreements (BAA, NDA). Trusted Advisor provides best practice recommendations. Config tracks resource configurations. CloudTrail logs API calls.

**Exam Tip:** "Compliance reports" or "audit documents" = AWS Artifact.

---

## Q18. [Difficulty: Medium] [Domain: Security and Compliance]

A company wants to encrypt data at rest in Amazon S3. Which AWS service manages the encryption keys?

A. AWS Shield
B. AWS Certificate Manager
C. AWS Key Management Service (KMS)
D. AWS Secrets Manager

**Correct Answer:** C

**Explanation:** AWS KMS (Key Management Service) creates and manages encryption keys used to encrypt data at rest across AWS services including S3, EBS, and RDS. Shield is for DDoS protection. Certificate Manager manages SSL/TLS certificates. Secrets Manager stores application secrets like database credentials.

**Exam Tip:** KMS = encryption keys. ACM = SSL/TLS certificates. Secrets Manager = passwords/API keys.

---

## Q19. [Difficulty: Tough] [Domain: Security and Compliance]

Which of the following statements about IAM policies is correct?

A. An explicit Allow always overrides an explicit Deny
B. If no policy explicitly allows an action, the action is allowed by default
C. An explicit Deny always overrides any Allow
D. IAM policies can only be attached to users, not groups or roles

**Correct Answer:** C

**Explanation:** In IAM policy evaluation, an explicit Deny always takes precedence over any Allow. By default, all actions are implicitly denied (deny by default). IAM policies can be attached to users, groups, and roles. An explicit Allow can overcome the implicit deny but cannot overcome an explicit Deny.

**Exam Tip:** IAM evaluation: Explicit Deny > Explicit Allow > Implicit Deny (default).

---

## Q20. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service continuously scans Amazon EC2 instances, container images in Amazon ECR, and Lambda functions for software vulnerabilities?

A. Amazon GuardDuty
B. Amazon Inspector
C. AWS Security Hub
D. AWS Trusted Advisor

**Correct Answer:** B

**Explanation:** Amazon Inspector is an automated vulnerability management service that continuously scans EC2 instances, ECR container images, and Lambda functions for software vulnerabilities and unintended network exposure. GuardDuty detects security threats from log analysis. Security Hub aggregates findings. Trusted Advisor provides best practice recommendations.

**Exam Tip:** Inspector = vulnerability SCANNING. GuardDuty = threat DETECTION from logs.

---

## Q56. [Difficulty: Tough] [Domain: Security and Compliance]

Under the AWS Shared Responsibility Model, which of the following is AWS responsible for when a customer uses AWS Lambda?

A. The application code deployed to Lambda
B. The IAM permissions attached to the Lambda function
C. The operating system and runtime environment patching
D. The environment variables stored in the Lambda configuration

**Correct Answer:** C

**Explanation:** For AWS Lambda (a serverless service), AWS manages the underlying infrastructure including the operating system, runtime patches, and compute fleet. The customer is responsible for their function code, IAM permissions, and configuration including environment variables. The more managed the service, the more AWS handles.

**Exam Tip:** Serverless services (Lambda, DynamoDB, S3) = AWS handles almost all infrastructure. Customer handles code, data, and access control.

---

## Q57. [Difficulty: Medium] [Domain: Security and Compliance]

An IAM user has a policy that explicitly allows `s3:GetObject` on all S3 buckets, but is a member of a group that has a policy explicitly denying `s3:GetObject` on a specific bucket. What happens when the user tries to access an object in that specific bucket?

A. Access is allowed because the user's policy takes precedence over the group policy
B. Access is denied because an explicit Deny always overrides an Allow
C. Access is allowed because individual policies override group policies
D. Access depends on which policy was created first

**Correct Answer:** B

**Explanation:** In IAM policy evaluation, an explicit Deny always takes precedence over any explicit Allow, regardless of where the policies are attached (user, group, or role). The order of policy creation or whether the policy is on the user or group does not matter. Explicit Deny is the final word.

**Exam Tip:** Explicit Deny ALWAYS wins. No matter how many Allow statements exist, one Deny overrules them all.

---

## Q58. [Difficulty: Tough] [Domain: Security and Compliance]

A company has an AWS Organization with multiple OUs. They apply an SCP to an OU that allows only `ec2:*` and `s3:*`. An IAM user in an account within that OU has an IAM policy granting `rds:*`. Can the user create RDS instances?

A. Yes, because the IAM policy explicitly allows it
B. No, because the SCP does not allow RDS actions and SCPs set the maximum permissions
C. Yes, because IAM policies override SCPs
D. It depends on whether the account is a management account

**Correct Answer:** B

**Explanation:** SCPs define the maximum permissions for accounts in an Organization. Even if an IAM policy grants `rds:*`, the SCP restricts the account to only EC2 and S3 actions. The effective permissions are the intersection of SCP permissions and IAM permissions. Note: SCPs do not affect the management (payer) account.

**Exam Tip:** Effective permissions = SCP ∩ IAM policy. SCPs set the ceiling; IAM policies grant within that ceiling. SCPs don't affect the management account.

---

## Q59. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service protects web applications from common web exploits such as SQL injection and cross-site scripting (XSS)?

A. AWS Shield
B. AWS WAF
C. Amazon GuardDuty
D. Amazon Inspector

**Correct Answer:** B

**Explanation:** AWS WAF (Web Application Firewall) protects web applications from common web exploits by letting you create rules that filter web traffic based on conditions like SQL injection patterns, XSS attempts, IP addresses, and geographic locations. Shield protects against DDoS. GuardDuty detects threats from log analysis. Inspector scans for vulnerabilities.

**Exam Tip:** SQL injection / XSS / web exploits = WAF. DDoS protection = Shield. Threat detection = GuardDuty.

---

## Q60. [Difficulty: Tough] [Domain: Security and Compliance]

A company experiences a large-scale DDoS attack on their application. Which combination of services provides BOTH automatic DDoS protection AND a dedicated 24/7 response team?

A. AWS WAF + Amazon GuardDuty
B. AWS Shield Standard + AWS WAF
C. AWS Shield Advanced + AWS WAF
D. Amazon Inspector + AWS Security Hub

**Correct Answer:** C

**Explanation:** AWS Shield Advanced provides enhanced DDoS protection with 24/7 access to the AWS DDoS Response Team (DRT), real-time attack visibility, financial protection against DDoS-related scaling charges, and integration with AWS WAF for application-layer protection. Shield Standard provides basic DDoS protection automatically and for free but does not include a response team.

**Exam Tip:** Shield Standard = automatic, free, basic DDoS protection. Shield Advanced = 24/7 DRT + financial protection + advanced detection (paid).

---

## Q61. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service uses machine learning to automatically discover, classify, and protect sensitive data such as personally identifiable information (PII) stored in Amazon S3?

A. Amazon GuardDuty
B. Amazon Macie
C. Amazon Inspector
D. AWS Config

**Correct Answer:** B

**Explanation:** Amazon Macie uses machine learning and pattern matching to discover and protect sensitive data in S3 buckets, such as PII, financial data, and credentials. It provides visibility into data security risks and can generate automated alerts. GuardDuty detects threats. Inspector scans for vulnerabilities. Config tracks resource configurations.

**Exam Tip:** Sensitive data discovery in S3 (PII, credit cards) = Macie. Threat detection from logs = GuardDuty.

---

## Q62. [Difficulty: Tough] [Domain: Security and Compliance]

A company wants to encrypt Amazon EBS volumes using a customer-managed key that they control, with the ability to define who can use the key and audit key usage. Which service should they use?

A. AWS CloudHSM
B. AWS Certificate Manager
C. AWS KMS with a customer managed key (CMK)
D. AWS Secrets Manager

**Correct Answer:** C

**Explanation:** AWS KMS with a customer managed key (CMK) allows you to create, manage, and control encryption keys. You can define key policies to control who can use and manage the key, enable automatic key rotation, and audit key usage via CloudTrail. CloudHSM provides dedicated hardware security modules (more control but more overhead). ACM manages SSL/TLS certificates. Secrets Manager stores secrets.

**Exam Tip:** Managed encryption keys with audit trail = KMS (CMK). Dedicated hardware for key management = CloudHSM.

---

## Q63. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service provides a multi-account environment setup with automated guardrails for governance and compliance?

A. AWS Organizations
B. AWS Control Tower
C. AWS Config
D. AWS IAM

**Correct Answer:** B

**Explanation:** AWS Control Tower sets up and governs a secure, multi-account AWS environment based on AWS best practices. It provides automated guardrails (preventive and detective) for governance. Organizations provides multi-account management and SCPs but does not automate the full landing zone setup. Config tracks configurations. IAM manages identities.

**Exam Tip:** Automated landing zone + guardrails + multi-account governance = Control Tower. Multi-account management + SCPs = Organizations.

---

## Q64. [Difficulty: Tough] [Domain: Security and Compliance]

What is the difference between preventive and detective guardrails in AWS Control Tower?

A. Preventive guardrails use AWS Config rules; detective guardrails use SCPs
B. Preventive guardrails use SCPs to disallow actions; detective guardrails use AWS Config rules to detect violations
C. Both types use SCPs to enforce compliance
D. Preventive guardrails send notifications; detective guardrails block actions

**Correct Answer:** B

**Explanation:** Preventive guardrails are implemented using SCPs and prevent actions that violate policies (e.g., preventing the disabling of CloudTrail). Detective guardrails are implemented using AWS Config rules and detect non-compliance after the fact (e.g., detecting that an S3 bucket is publicly accessible). Preventive = proactive block. Detective = retroactive detection.

**Exam Tip:** Preventive guardrails = SCPs (block actions). Detective guardrails = AWS Config rules (detect and alert).

---

## Q65. [Difficulty: Medium] [Domain: Security and Compliance]

Which AWS service aggregates security findings from services like GuardDuty, Inspector, Macie, and third-party tools into a single dashboard with automated compliance checks?

A. AWS CloudTrail
B. AWS Trusted Advisor
C. AWS Security Hub
D. Amazon Detective

**Correct Answer:** C

**Explanation:** AWS Security Hub provides a comprehensive view of your security posture across AWS accounts. It aggregates, organizes, and prioritizes security findings from multiple AWS services and partner tools. It also runs automated compliance checks against frameworks like CIS AWS Foundations Benchmark. CloudTrail logs API calls. Trusted Advisor provides best practice checks. Detective investigates security findings.

**Exam Tip:** Centralized security dashboard + aggregated findings + compliance checks = Security Hub.

---

## Q66. [Difficulty: Medium] [Domain: Security and Compliance]

A company needs to download AWS SOC 2 and ISO 27001 compliance reports to share with their auditors. Which service provides these documents?

A. AWS Security Hub
B. AWS Artifact
C. AWS Trusted Advisor
D. AWS Config

**Correct Answer:** B

**Explanation:** AWS Artifact provides on-demand access to AWS security and compliance reports such as SOC 1/2/3, PCI DSS, ISO 27001, and other certifications. You can also review and accept AWS agreements like the BAA. Security Hub aggregates security findings. Trusted Advisor provides recommendations. Config tracks resource configurations.

**Exam Tip:** Compliance reports and audit documents for download = AWS Artifact. Always the answer for SOC, ISO, PCI questions.

---

## Q67. [Difficulty: Tough] [Domain: Security and Compliance]

Which of the following actions requires the use of the AWS root account and cannot be performed by an IAM user? (Choose TWO)

A. Creating an S3 bucket
B. Closing the AWS account
C. Launching an EC2 instance
D. Changing the AWS Support plan
E. Creating an IAM administrator user

**Correct Answer:** B, D

**Explanation:** Certain actions require root account access: closing the AWS account, changing the account name/email/root password, changing the Support plan, restoring IAM user permissions, creating CloudFront key pairs, and configuring an MFA delete on S3. Creating S3 buckets, launching EC2 instances, and creating IAM users can all be done by IAM users with appropriate permissions.

**Exam Tip:** Root-only tasks: close account, change support plan, change account email, enable MFA delete on S3, create CloudFront key pair.

---

## Q68. [Difficulty: Medium] [Domain: Security and Compliance]

A company wants to enable Multi-Factor Authentication (MFA) for all IAM users accessing the AWS Management Console. What is the effect of MFA?

A. It encrypts all data stored in AWS
B. It replaces the need for passwords
C. It adds a second layer of authentication beyond just a password
D. It automatically rotates access keys

**Correct Answer:** C

**Explanation:** MFA adds a second factor of authentication — in addition to the username and password, users must provide a code from an MFA device (virtual authenticator, hardware key, etc.). It does not encrypt data, replace passwords, or rotate keys. MFA significantly reduces the risk of unauthorized access even if credentials are compromised.

**Exam Tip:** MFA = something you know (password) + something you have (MFA device). Strongly recommended for root and all human users.

---

## Q69. [Difficulty: Tough] [Domain: Security and Compliance]

A Security Group associated with an EC2 instance has an inbound rule allowing HTTP traffic (port 80) from anywhere. No outbound rules have been explicitly configured (default outbound rule allows all traffic). A user sends an HTTP request to the instance. Will the response reach the user?

A. No, because there is no explicit outbound rule for HTTP
B. Yes, because Security Groups are stateful — return traffic is automatically allowed
C. No, because NACLs will block the response
D. Yes, but only if the NACL also has an outbound rule allowing the traffic

**Correct Answer:** B

**Explanation:** Security Groups are stateful. If an inbound rule allows traffic, the return (response) traffic is automatically allowed regardless of outbound rules. Since the inbound rule allows HTTP, the response will go back to the user. NACLs are stateless, so they would need explicit outbound rules, but this question focuses on Security Groups.

**Exam Tip:** Stateful (Security Groups) = return traffic auto-allowed. Stateless (NACLs) = must explicitly allow both directions.

---

## Q70. [Difficulty: Tough] [Domain: Security and Compliance]

A company's NACL has the following inbound rules in order: Rule 100: Allow HTTP (80) from 0.0.0.0/0. Rule 200: Deny HTTP (80) from 10.0.1.0/24. Rule *: Deny all. A request comes from IP 10.0.1.50 on port 80. What happens?

A. The request is denied because Rule 200 explicitly denies traffic from 10.0.1.0/24
B. The request is allowed because Rule 100 is evaluated first and matches
C. The request is denied because the default rule denies all
D. The rules cancel each other out and the request is allowed by default

**Correct Answer:** B

**Explanation:** NACLs evaluate rules in numerical order (lowest number first). Rule 100 allows HTTP from 0.0.0.0/0 (all IPs). Since 10.0.1.50 matches this rule, the traffic is allowed and evaluation stops. Rule 200 is never evaluated for this request. This is why rule ordering matters for NACLs.

**Exam Tip:** NACLs evaluate rules in order (lowest number first). First match wins. Place more specific deny rules BEFORE broader allow rules.

---

## Q71. [Difficulty: Medium] [Domain: Security and Compliance]

A company wants to verify that their AWS environment follows security best practices such as checking if MFA is enabled on the root account, if S3 buckets are publicly accessible, and if security groups allow unrestricted access. Which service provides these checks?

A. Amazon Inspector
B. AWS Trusted Advisor
C. Amazon GuardDuty
D. AWS CloudTrail

**Correct Answer:** B

**Explanation:** AWS Trusted Advisor provides best practice checks across five categories including security. Security checks include MFA on root, S3 bucket permissions, unrestricted security groups, IAM access key usage, and more. Inspector scans for software vulnerabilities. GuardDuty detects threats. CloudTrail logs API activity.

**Exam Tip:** Best practice checks (security, cost, performance, fault tolerance, service limits) = Trusted Advisor.

---

## Q72. [Difficulty: Tough] [Domain: Security and Compliance]

A company needs to investigate a security incident and determine which IAM user modified a specific security group, when the change was made, and from which IP address. Which service should they use?

A. AWS Config
B. AWS CloudTrail
C. Amazon CloudWatch
D. AWS Security Hub

**Correct Answer:** B

**Explanation:** AWS CloudTrail records all API calls made in your AWS account, including the identity of the caller, the timestamp, the source IP address, and the request/response details. This makes it the primary tool for security auditing and forensic investigation. Config shows what changed in resource configuration. CloudWatch monitors performance metrics. Security Hub aggregates findings.

**Exam Tip:** Security investigation (who did what, when, from where) = CloudTrail. Resource configuration changes = Config.

---

## Q73. [Difficulty: Medium] [Domain: Security and Compliance]

Under the Shared Responsibility Model, when using Amazon S3, which of the following is the CUSTOMER's responsibility?

A. Physical security of the storage infrastructure
B. Ensuring S3 bucket policies and access controls are properly configured
C. Maintaining the durability of stored objects (11 nines)
D. Patching the underlying S3 infrastructure

**Correct Answer:** B

**Explanation:** For Amazon S3, the customer is responsible for data management including configuring bucket policies, access controls (IAM, bucket policies, ACLs), encryption settings, and versioning. AWS is responsible for the physical infrastructure, durability of storage, and maintaining the S3 service itself.

**Exam Tip:** Customer handles: data classification, access policies, encryption choices. AWS handles: infrastructure, durability, availability of the service.

---

## Q74. [Difficulty: Tough] [Domain: Security and Compliance]

A company wants to ensure that no AWS resources are deployed outside of the eu-west-1 and eu-central-1 Regions across all accounts in their AWS Organization. What should they use?

A. IAM policies restricting Region access for each user
B. AWS Config rules to detect resources in unauthorized Regions
C. SCP attached to the Organization root that denies actions outside allowed Regions
D. AWS Control Tower Region deny guardrail

**Correct Answer:** C

**Explanation:** An SCP (Service Control Policy) attached to the Organization root or specific OUs can include a condition that denies all actions except in the allowed Regions (using `aws:RequestedRegion` condition key). This enforces Region restrictions across all accounts in the Organization. IAM policies would need to be applied individually. Config rules detect but don't prevent. Control Tower guardrails are also SCPs but the most direct approach is creating a custom SCP.

**Exam Tip:** Region restriction across an Organization = SCP with `aws:RequestedRegion` condition. SCPs are the most effective guardrail for Organization-wide restrictions.

---

## Q75. [Difficulty: Medium] [Domain: Security and Compliance]

Which type of encryption does AWS provide by default for data at rest in Amazon S3 as of January 2023?

A. Client-side encryption
B. No encryption by default
C. Server-side encryption with Amazon S3 managed keys (SSE-S3)
D. Server-side encryption with KMS keys (SSE-KMS)

**Correct Answer:** C

**Explanation:** Since January 2023, Amazon S3 automatically applies server-side encryption with S3 managed keys (SSE-S3) to all new objects by default, at no additional cost. Customers can optionally choose SSE-KMS or SSE-C for additional control over encryption keys. Client-side encryption is managed by the customer before uploading.

**Exam Tip:** S3 encrypts all new objects by default using SSE-S3 (AES-256). No action needed. Optional upgrades: SSE-KMS (audit trail) or SSE-C (customer manages keys).
