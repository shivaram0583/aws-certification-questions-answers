# AWS Storage Gateway

## What it is
AWS Storage Gateway is a hybrid cloud storage service that connects on-premises environments to AWS cloud storage. It provides a set of storage protocols (NFS, SMB, iSCSI, iSCSI VTL) that integrate with S3, EBS, and Glacier behind the scenes. You deploy a gateway VM or hardware appliance on-premises, and it acts as a bridge between your local environment and AWS.

## Category
Storage — Hybrid Cloud Storage

## Core use case
Extending on-premises storage to the cloud, cloud migration, backup and archival to AWS, and disaster recovery — all while keeping access transparent to on-premises applications.

## Key features
- **Three gateway types:**
  - **S3 File Gateway** — stores files as objects in S3 via NFS/SMB protocols; on-premises apps see a file share, data lands in S3
  - **Volume Gateway** — block storage (iSCSI) backed by S3 with EBS snapshots
    - **Stored volumes** — full data on-premises, async backup to AWS
    - **Cached volumes** — primary data in S3, frequently accessed data cached locally
  - **Tape Gateway** — virtual tape library (VTL) backed by S3 and Glacier; replaces physical tape backup infrastructure
- **Local caching** — frequently accessed data cached on-premises for low-latency access
- **Seamless integration** — on-premises applications use standard protocols; no code changes needed
- **Data transfer** — encrypted in transit (SSL/TLS) and at rest
- **Deployment options** — VM (VMware, Hyper-V, KVM) or dedicated hardware appliance

## Pricing model
- Pay for **storage used** in AWS (S3, EBS snapshots, Glacier)
- **Gateway hourly fee** per gateway activated
- **Data transfer** charges (standard AWS data transfer pricing)
- No upfront costs or long-term commitments
- No free tier for Storage Gateway itself

## Security/compliance angle
- **Encryption in transit** (SSL/TLS) between gateway and AWS
- **Encryption at rest** using SSE-S3 or SSE-KMS for data stored in AWS
- **IAM policies** control access to gateway resources
- **VPC endpoint support** — traffic stays on AWS private network
- Data stored in S3/Glacier inherits all S3 security features (bucket policies, versioning, Object Lock)
- Useful for compliance scenarios requiring offsite backup

## Common exam traps
- **Storage Gateway = hybrid** — if the question mentions on-premises + AWS, think Storage Gateway
- Know the **three types**: File, Volume, Tape — and what each connects to
- **File Gateway → S3**, **Volume Gateway → EBS/S3**, **Tape Gateway → S3/Glacier**
- Don't confuse with **DataSync** — DataSync is for one-time or scheduled bulk data transfers; Storage Gateway is for ongoing hybrid access
- Don't confuse with **Transfer Family** — that's for SFTP/FTP file transfers to S3
- If the question mentions **replacing tape backups** → Tape Gateway
- If the question says **hybrid cloud storage** or **on-premises file share backed by S3** → File Gateway

## Compare with

| Feature | Storage Gateway | DataSync | Transfer Family | Snow Family |
|---|---|---|---|---|
| Purpose | Hybrid storage access | Data transfer/sync | SFTP/FTP to S3 | Offline data migration |
| Direction | Bidirectional | One-way sync | Inbound files | Physical transport |
| Protocol | NFS, SMB, iSCSI | Agent-based | SFTP, FTP, FTPS | Physical device |
| On-prem component | Gateway VM/appliance | DataSync agent | None | Snow device |
| Best for | Ongoing hybrid access | Bulk migration/sync | External file uploads | Massive offline transfer |

## Example scenario
> A company wants to keep using their existing backup software with tape-based workflows but store backups in the cloud instead of managing physical tapes. → **AWS Storage Gateway (Tape Gateway)** — provides a virtual tape library backed by S3 and Glacier.

## Quick memory hook
**Storage Gateway = "Bridge between on-premises and AWS."** Three flavors: **File** (S3), **Volume** (EBS), **Tape** (Glacier). If you see "hybrid" + "on-premises" in a question → Storage Gateway.
