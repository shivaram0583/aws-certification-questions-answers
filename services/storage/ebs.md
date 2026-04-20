# Amazon EBS (Elastic Block Store)

## What it is
Amazon EBS provides persistent block-level storage volumes for use with EC2 instances. Think of it as a virtual hard drive that you attach to your EC2 instance. Unlike instance store (ephemeral storage), EBS data persists independently from the life of the instance. Each EBS volume is automatically replicated **within its Availability Zone** to protect against hardware failure.

## Category
Storage — Block Storage

## Core use case
Providing durable, high-performance block storage for EC2 instances that need persistent data (OS drives, databases, application data).

## Key features
- **Persistent storage** — data survives instance stop/start (not termination by default for root volumes, but configurable)
- **Single AZ** — an EBS volume exists in one AZ only; cannot be attached to instances in another AZ
- **Snapshots** — point-in-time backups stored in S3 (region-level); can be used to create volumes in other AZs or regions
- **Encryption** — supports encryption at rest (AES-256) and in transit between EC2 and EBS; uses AWS KMS keys
- **Volume types:**
  - **gp3 / gp2** — General Purpose SSD (default, balanced price/performance)
  - **io2 / io1** — Provisioned IOPS SSD (high-performance for databases)
  - **st1** — Throughput Optimized HDD (big data, data warehouses)
  - **sc1** — Cold HDD (lowest cost, infrequent access)
- **Elastic Volumes** — resize, change type, or adjust IOPS without downtime
- **Multi-Attach** — io2 volumes can attach to multiple EC2 instances in the same AZ (niche feature)

## Pricing model
- Pay for **provisioned storage** (GB/month) regardless of usage
- Additional charges for provisioned IOPS (io2/io1) and throughput
- Snapshot storage charged per GB stored in S3
- **Free Tier:** 30 GB of EBS General Purpose (gp2/gp3) storage per month for 12 months

## Security/compliance angle
- Supports **encryption at rest and in transit** using AWS KMS
- Snapshots can be encrypted; unencrypted snapshots can be copied as encrypted
- IAM policies control who can create, attach, delete volumes and snapshots
- Snapshots can be shared across accounts (public or private)
- Falls under **customer responsibility** to enable encryption and manage access

## Common exam traps
- EBS is **single AZ**, not multi-AZ — don't confuse with EFS
- EBS volumes can only attach to EC2 instances **in the same AZ**
- To move a volume across AZs: snapshot → create volume in new AZ
- Root EBS volumes are **deleted by default** on instance termination (can be changed)
- EBS ≠ instance store — instance store is ephemeral, EBS is persistent
- Snapshots are **incremental** but you can delete any snapshot independently
- gp3 is the newer default; gp2 is older — both are General Purpose SSD

## Compare with

| Feature | EBS | EFS | S3 | Instance Store |
|---|---|---|---|---|
| Storage type | Block | File (NFS) | Object | Block |
| Scope | Single AZ | Multi-AZ | Regional | Single instance |
| Persistence | Persistent | Persistent | Persistent | Ephemeral |
| Access | One EC2 (usually) | Multiple EC2 | Anywhere (API) | One EC2 |
| Use case | Boot volumes, DBs | Shared files | Objects, backups | Temp/cache |
| Pricing | Provisioned GB | Pay per use | Pay per use | Included with EC2 |

## Example scenario
> A company runs a MySQL database on an EC2 instance and needs storage that persists when the instance is stopped, with the ability to take backups. → **Amazon EBS** (io2 for high-performance DB workloads, with snapshots for backups).

## Quick memory hook
**EBS = "Elastic Block Store" = virtual hard drive for EC2.** One volume → one AZ → one instance (usually). Persistent. Snapshot to move or backup.
