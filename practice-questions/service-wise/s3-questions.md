# Amazon S3 — Practice Questions

---

## Q1. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company stores critical business data in Amazon S3 and wants to understand the durability guarantee. What level of durability does Amazon S3 Standard provide for objects?

A. 99.9% durability
B. 99.99% durability
C. 99.999999999% (11 nines) durability
D. 100% durability

**Correct Answer:** C

**Explanation:** Amazon S3 Standard is designed for 99.999999999% (11 nines) durability, meaning that if you store 10 million objects, you can expect to lose a single object once every 10,000 years on average. S3 achieves this by automatically replicating data across a minimum of three Availability Zones within a Region. No storage service guarantees 100% durability.

**Exam Tip:** S3 durability = 11 nines (99.999999999%). S3 Standard availability = 99.99%. Durability is about not losing data; availability is about being able to access it.

---

## Q2. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company has data in Amazon S3 that is accessed frequently for the first 30 days, rarely accessed for the next 60 days, and never accessed after 90 days. They want to minimize storage costs automatically. Which S3 feature should they configure?

A. S3 Versioning with MFA Delete
B. S3 Lifecycle policies
C. S3 Cross-Region Replication
D. S3 Intelligent-Tiering

**Correct Answer:** B

**Explanation:** S3 Lifecycle policies allow you to define rules that automatically transition objects between storage classes based on their age — for example, from S3 Standard to S3 Standard-IA after 30 days, to S3 Glacier after 90 days, and delete after a set period. Versioning tracks object versions. Cross-Region Replication copies objects to another Region. Intelligent-Tiering moves objects based on access patterns but does not support time-based deletion rules.

**Exam Tip:** "Automatically move/delete objects based on age" = Lifecycle policies. "Automatically move objects based on access patterns" = Intelligent-Tiering.

---

## Q3. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to host a static website (HTML, CSS, JavaScript) with low cost and no server management. Which AWS service can serve this purpose?

A. Amazon EC2 with Apache web server
B. AWS Lambda with API Gateway
C. Amazon S3 static website hosting
D. Amazon RDS

**Correct Answer:** C

**Explanation:** Amazon S3 can host static websites directly by enabling the static website hosting feature on a bucket. It serves HTML, CSS, JavaScript, and images without any server to manage. Combined with CloudFront, it provides global low-latency delivery. EC2 requires server management. Lambda with API Gateway is for dynamic APIs. RDS is a database service.

**Exam Tip:** Static website (no server-side processing) = S3 static hosting. Dynamic website (server-side code) = EC2 or Elastic Beanstalk. S3 + CloudFront = fast static site globally.

---

## Q4. [Difficulty: Tough] [Domain: Security and Compliance]

A company stores sensitive financial records in Amazon S3. They want to ensure all objects are encrypted at rest using encryption keys they fully control, with the ability to audit key usage via AWS CloudTrail. Which encryption option should they choose?

A. SSE-S3 (server-side encryption with S3-managed keys)
B. SSE-KMS (server-side encryption with AWS KMS keys)
C. SSE-C (server-side encryption with customer-provided keys)
D. No encryption — S3 is secure by default

**Correct Answer:** B

**Explanation:** SSE-KMS uses AWS Key Management Service to encrypt objects. It provides customer control over key policies, automatic key rotation, and a full audit trail of key usage in CloudTrail. SSE-S3 uses AWS-managed keys with no audit trail of individual key usage. SSE-C requires the customer to manage and supply keys with each request — no CloudTrail auditing of the key itself. While S3 encrypts by default with SSE-S3, sensitive data often requires KMS for compliance.

**Exam Tip:** Need audit trail of key usage = SSE-KMS. Default encryption with no extra config = SSE-S3. Customer supplies their own key per request = SSE-C.

---

## Q5. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company needs to store archival data that is accessed less than once per year and can tolerate retrieval times of 12–48 hours. Which S3 storage class offers the LOWEST cost?

A. S3 Standard
B. S3 Standard-Infrequent Access (S3 Standard-IA)
C. S3 Glacier Flexible Retrieval
D. S3 Glacier Deep Archive

**Correct Answer:** D

**Explanation:** S3 Glacier Deep Archive is the lowest-cost S3 storage class, designed for data that is accessed very rarely (once or twice a year) and can tolerate retrieval times of 12–48 hours. It is ideal for regulatory archives, compliance records, and long-term backups. Glacier Flexible Retrieval offers retrieval in minutes to hours at slightly higher cost. Standard-IA is for infrequently accessed data needing millisecond access. Standard is for frequently accessed data.

**Exam Tip:** Cheapest storage + 12-48 hr retrieval = Glacier Deep Archive. Minutes-to-hours retrieval = Glacier Flexible Retrieval. Millisecond retrieval + infrequent = Standard-IA.

---
