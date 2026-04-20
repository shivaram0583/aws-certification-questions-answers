# AWS IAM (Identity and Access Management)

## What it is
AWS IAM is a global service that lets you securely control access to AWS services and resources. You create users, groups, roles, and policies to define who can do what in your AWS account. IAM is free to use and is foundational to AWS security.

## Category
Security

## Core use case
When a company needs to manage access to AWS resources — creating user accounts, assigning permissions, enforcing least privilege, enabling cross-account access, or integrating with identity providers.

## Key features
- **Users:** Individual identities with long-term credentials
- **Groups:** Collections of users with shared permissions
- **Roles:** Temporary credentials for services, applications, or cross-account access
- **Policies:** JSON documents defining permissions (Allow/Deny on actions/resources)
- Multi-Factor Authentication (MFA) for extra security
- Password policies (complexity, rotation)
- Identity federation (SAML 2.0, OIDC, AWS IAM Identity Center)
- Access keys for programmatic access (CLI/SDK)
- Policy types: AWS managed, customer managed, inline
- IAM Access Analyzer to identify resources shared externally
- Credential reports and access advisor for auditing
- Service-linked roles (pre-defined for AWS services)

## Pricing model
- **IAM is completely free**
- No charge for users, groups, roles, or policies
- You pay for the AWS resources users access, not for IAM itself

## Security/compliance angle
- **Root account:** has full access — secure with MFA, don't use for daily tasks
- **Principle of Least Privilege:** grant only the permissions needed
- IAM policies are evaluated as deny-by-default
- Explicit Deny always overrides Allow
- Use roles instead of access keys when possible (temporary credentials)
- Enable CloudTrail to log all IAM API calls
- IAM is **global** — not Region-specific
- Customer is fully responsible for IAM configuration

## Common exam traps
- **IAM is global** — users and roles are not created per Region
- **Root account ≠ IAM admin user** — root has power that can't be restricted by IAM policies
- **Roles provide temporary credentials** — don't confuse with users (long-term credentials)
- **Groups cannot contain other groups** — only users
- **Policies don't grant permissions by themselves** — they must be attached to a user, group, or role
- **SCPs (from Organizations) restrict IAM** — but SCPs themselves are not IAM policies

## Compare with
| Service | Difference |
|---------|-----------|
| **AWS Organizations** | Multi-account management and SCPs (restrict what accounts can do) |
| **IAM Identity Center** | Centralized SSO for multiple AWS accounts and business applications |
| **Amazon Cognito** | User identity for web/mobile apps (sign-up, sign-in for end users) |
| **AWS STS** | Issues temporary security credentials (used by IAM roles internally) |

## Example scenario
A company has developers who need access to EC2 and S3, and a finance team that needs access only to billing dashboards. The admin creates two IAM groups — "Developers" and "Finance" — and attaches appropriate policies to each. All users have MFA enabled. EC2 instances use IAM roles to access S3 without hardcoded credentials.

## Quick memory hook
**"IAM = Who can do what — Users, Groups, Roles, Policies — always free, always global"**
