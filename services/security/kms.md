# AWS KMS

## What it is
AWS Key Management Service (KMS) lets you **create, manage, and control encryption keys** used to encrypt your data across AWS services. It provides centralized key management with built-in auditing via CloudTrail. KMS integrates natively with most AWS services for seamless encryption at rest.

## Category
Security, Identity & Compliance — Encryption & Key Management

## Core use case
Manage encryption keys centrally and encrypt data at rest across AWS services like S3, EBS, RDS, and more.

## Key features
- **Create and manage symmetric and asymmetric encryption keys**
- **Key types:**
  - **AWS managed keys** — created and managed by AWS for specific services (automatic)
  - **Customer managed keys (CMKs)** — created and managed by you (full control)
  - **AWS owned keys** — used by AWS internally, not visible in your account
- **Automatic key rotation** — yearly rotation for customer managed keys (optional)
- **Envelope encryption** — KMS encrypts a data key, which encrypts your data
- **Integrated with 100+ AWS services** — S3, EBS, RDS, Redshift, Lambda, SQS, etc.
- **CloudTrail logging** — every use of a KMS key is logged for auditing
- **Grants and key policies** — fine-grained access control to keys
- **Regional service** — keys are created and stored within a specific AWS Region

## Pricing model
- **Per key** — $1/month per customer managed key
- **Per request** — charge per API call (encrypt, decrypt, generate data key)
- **Free tier** — AWS managed keys are free to store (you pay per request)
- No charge for automatic key rotation

## Security/compliance angle
- Keys never leave KMS unencrypted — hardware security modules (HSMs) protect them
- Meets compliance requirements: PCI DSS, HIPAA, FedRAMP
- CloudTrail records every key usage for audit trails
- Supports key policies + IAM policies for access control
- Regional isolation — keys don't cross region boundaries

## Common exam traps
- KMS is **regional** — a key in us-east-1 cannot be used directly in eu-west-1
- KMS manages **encryption keys**, not the encryption process itself for large data (uses envelope encryption)
- **AWS managed keys** vs **Customer managed keys** — customer managed give more control (rotation, deletion, policies)
- KMS ≠ CloudHSM — KMS is multi-tenant managed service; CloudHSM is dedicated single-tenant HSM hardware
- "Encryption at rest" for S3, EBS, RDS → think **KMS**
- You cannot export KMS keys in plaintext

## Compare with

| Service | Difference |
|---------|------------|
| AWS CloudHSM | CloudHSM provides dedicated HSM hardware (single-tenant); KMS is a managed multi-tenant service |
| S3 SSE | S3 Server-Side Encryption uses KMS keys; KMS is the key management layer underneath |
| AWS Secrets Manager | Secrets Manager stores secrets (passwords, API keys); KMS manages encryption keys |
| AWS Certificate Manager | ACM manages SSL/TLS certificates; KMS manages encryption keys for data at rest |

## Example scenario
A healthcare company stores patient records in S3 and uses KMS customer managed keys to encrypt all objects at rest. They enable automatic key rotation and use CloudTrail to log every time the key is used — meeting their HIPAA compliance audit requirements.

## Quick memory hook
**KMS = key ring for encryption** — you manage the keys, AWS services use them to lock (encrypt) your data at rest.
