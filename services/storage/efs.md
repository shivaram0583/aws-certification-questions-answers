# Amazon EFS (Elastic File System)

## What it is
Amazon EFS is a fully managed, scalable, shared file storage service that uses the NFS (Network File System) protocol. It allows multiple EC2 instances across multiple Availability Zones to access the same file system simultaneously. EFS automatically grows and shrinks as you add and remove files — no provisioning needed.

## Category
Storage — File Storage (NFS)

## Core use case
Shared file storage that multiple EC2 instances (or Lambda, ECS, Fargate) need to read/write concurrently — content management, web serving, data sharing, home directories.

## Key features
- **Multi-AZ** — data is stored redundantly across multiple AZs in a region (by default)
- **Shared access** — thousands of EC2 instances can mount the same file system concurrently
- **Auto-scaling** — grows and shrinks automatically, no capacity planning needed
- **Linux only** — uses NFSv4 protocol; **not compatible with Windows** (use FSx for Windows)
- **Storage classes:**
  - **Standard** — frequently accessed data
  - **Infrequent Access (IA)** — lower cost for rarely accessed files
  - **One Zone / One Zone-IA** — single AZ, lower cost for non-critical data
- **Lifecycle management** — automatically moves files to IA based on access patterns
- **Performance modes:** General Purpose (default) and Max I/O
- **Throughput modes:** Bursting, Provisioned, and Elastic
- **Encryption** — supports encryption at rest (KMS) and in transit

## Pricing model
- **Pay per use** — charged only for storage consumed (no pre-provisioning)
- Standard: ~$0.30/GB-month; IA: ~$0.025/GB-month (significant savings)
- Additional charges for provisioned throughput (if selected)
- One Zone classes are ~47% cheaper than Standard multi-AZ
- **No free tier** for EFS

## Security/compliance angle
- **Encryption at rest** using AWS KMS and **in transit** using TLS
- **POSIX-compliant** file permissions (user/group/other)
- **Security groups** control network access to the file system
- **IAM policies** and **EFS Access Points** for application-level access control
- VPC-based — accessible only from within the VPC (or via VPN/Direct Connect)

## Common exam traps
- EFS is **Linux only** — if the question mentions Windows, the answer is **FSx for Windows File Server**
- EFS is **multi-AZ** by default; EBS is **single AZ** — key differentiator
- EFS is **pay-per-use**, EBS is pay-per-provisioned — know the pricing difference
- Don't confuse EFS (file storage/NFS) with S3 (object storage/API) — EFS mounts like a drive
- EFS can be used with **Lambda** (not just EC2)
- EFS supports **thousands of concurrent connections**; EBS typically supports one

## Compare with

| Feature | EFS | EBS | S3 | FSx for Windows |
|---|---|---|---|---|
| Storage type | File (NFS) | Block | Object | File (SMB) |
| Scope | Multi-AZ | Single AZ | Regional | Multi-AZ |
| Protocol | NFSv4 | N/A (block) | HTTP/API | SMB |
| OS support | Linux only | Any (EC2) | Any | Windows |
| Scaling | Automatic | Manual resize | Unlimited | Manual |
| Pricing | Pay per use | Provisioned | Pay per use | Provisioned |
| Shared access | Yes (thousands) | No (usually 1) | Yes (API) | Yes |

## Example scenario
> A company has a fleet of Linux-based web servers across multiple AZs that all need to read and write to the same shared content directory. → **Amazon EFS** (shared NFS file system, multi-AZ, auto-scaling).

## Quick memory hook
**EFS = "Elastic FILE System" = shared drive for Linux.** Multiple instances, multiple AZs, auto-scales, pay only for what you use. Windows? → FSx.
