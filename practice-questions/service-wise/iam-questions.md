# AWS IAM — Practice Questions

---

## Q1. [Difficulty: Medium] [Domain: Security and Compliance]

A company has multiple developers who need access to AWS resources. The security team wants to assign permissions efficiently so that all developers in the same team receive identical permissions. Which IAM feature should they use?

A. Create individual IAM policies for each developer
B. Assign permissions directly to each IAM user
C. Create an IAM group for the team and attach policies to the group
D. Share a single IAM user account among all developers

**Correct Answer:** C

**Explanation:** IAM groups allow you to organize IAM users and attach policies to the group. All users in the group inherit the group's permissions, making it easy to manage permissions at scale. Creating individual policies or assigning permissions per user is inefficient and error-prone. Sharing a single user account violates security best practices and makes auditing impossible.

**Exam Tip:** Best practice: assign permissions to groups, then add users to groups. Never share credentials. Never assign policies directly to individual users when groups make sense.

---

## Q2. [Difficulty: Tough] [Domain: Security and Compliance]

An application running on an Amazon EC2 instance needs to access objects in an Amazon S3 bucket. What is the MOST secure way to grant this access without embedding credentials in the application code?

A. Store AWS access keys in the application's configuration file
B. Attach an IAM role with an S3 access policy to the EC2 instance
C. Create an IAM user and hard-code the access keys in the application
D. Make the S3 bucket public so no credentials are needed

**Correct Answer:** B

**Explanation:** IAM roles provide temporary security credentials that are automatically rotated by AWS. When you attach a role to an EC2 instance (via an instance profile), the application can access AWS services without storing long-term credentials. Embedding access keys in code or config files is a security risk. Making the bucket public exposes data to everyone on the internet.

**Exam Tip:** Application on EC2 needs AWS access = IAM role (instance profile). NEVER hard-code credentials. Roles provide temporary credentials that rotate automatically.

---

## Q3. [Difficulty: Medium] [Domain: Security and Compliance]

Which of the following is an AWS best practice for the root account?

A. Use the root account for all daily administrative tasks
B. Create access keys for the root account for programmatic access
C. Enable Multi-Factor Authentication (MFA) and use the root account only for tasks that require it
D. Share root credentials with the security team via a shared password manager

**Correct Answer:** C

**Explanation:** AWS best practice is to enable MFA on the root account and restrict its usage to tasks that exclusively require root access (e.g., closing the account, changing the support plan). Daily administrative tasks should be performed using IAM users or roles with appropriate permissions. Root access keys should not be created, and root credentials should never be shared.

**Exam Tip:** Root account: enable MFA, do not create access keys, do not use for daily tasks, do not share. Use IAM admin users for day-to-day work.

---

## Q4. [Difficulty: Tough] [Domain: Security and Compliance]

An IAM user has the following policy attached: a policy that explicitly allows `s3:PutObject` on all buckets. The user is also a member of a group that has a policy explicitly denying `s3:PutObject` on the bucket `arn:aws:s3:::confidential-data/*`. What happens when the user tries to upload an object to the `confidential-data` bucket?

A. The upload succeeds because the user's Allow policy takes precedence
B. The upload is denied because an explicit Deny always overrides any Allow
C. The upload succeeds because individual policies override group policies
D. The result depends on the order in which the policies were created

**Correct Answer:** B

**Explanation:** In IAM policy evaluation, an explicit Deny always takes precedence over any Allow, regardless of where the policies are attached. The group's explicit Deny on `confidential-data` overrides the user's Allow on all buckets. Policy creation order does not matter. Individual policies do not override group policies — all policies are evaluated together and the most restrictive result applies.

**Exam Tip:** IAM evaluation order: Explicit Deny beats Explicit Allow beats Implicit Deny (default). One Deny anywhere = denied. This is the #1 tested IAM concept.

---

## Q5. [Difficulty: Medium] [Domain: Security and Compliance]

A company wants to follow the principle of least privilege when granting IAM permissions to its employees. Which of the following BEST describes this principle?

A. Grant all employees full administrative access and revoke permissions as issues arise
B. Grant only the minimum permissions required to perform a specific job function
C. Grant read-only access to all services and require employees to request elevated access for every action
D. Create a single IAM policy with all permissions and attach it to every user

**Correct Answer:** B

**Explanation:** The principle of least privilege means granting only the permissions that are strictly required for a user, group, or role to perform their intended tasks — nothing more. This minimizes the blast radius of a compromised account or accidental misconfiguration. Granting full admin access violates this principle. Read-only everywhere with manual escalation is impractical. A single all-access policy is the opposite of least privilege.

**Exam Tip:** Least privilege = minimum necessary permissions. Start with zero permissions and add only what's needed. AWS recommends using IAM Access Analyzer to identify unused permissions.

---
