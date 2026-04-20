# AWS Snow Family

## What it is
The AWS Snow Family is a collection of physical devices used to move large amounts of data into and out of AWS when network transfer is too slow, expensive, or impractical. The devices range from small portable units to a literal shipping container on a truck. AWS ships the device to you, you load your data, and ship it back.

## Category
Migration & Transfer

## Core use case
Large-scale physical data migration to AWS when network-based transfer is not feasible due to bandwidth, time, or cost constraints.

## Key features
- **Snowcone** — smallest device
  - 8 TB HDD or 14 TB SSD storage
  - Lightweight (4.5 lbs), portable, rugged
  - Can run edge computing (EC2 instances, IoT)
  - DataSync agent pre-installed
- **Snowball Edge** — mid-range device
  - **Storage Optimized**: 80 TB usable storage
  - **Compute Optimized**: 80 TB storage + powerful GPU/CPU for edge computing
  - Run Lambda functions and EC2 at the edge
  - Can cluster multiple devices together
- **Snowmobile** — largest option
  - 100 PB (petabytes) per truck
  - A literal 45-foot shipping container pulled by a semi-truck
  - For exabyte-scale migrations
  - GPS tracking, 24/7 video surveillance, armed escort optional
- **Encryption** — all data is automatically encrypted with 256-bit keys (KMS)
- **Tamper-resistant** — devices are tamper-evident and secure
- **AWS OpsHub** — graphical tool to manage Snow devices

## Pricing model
- Pay per job (service fee + shipping days)
- On-demand or committed use pricing
- Data transfer INTO AWS is free
- Additional charges for edge computing usage
- Snowmobile: custom pricing (contact AWS)

## Security/compliance angle
- All data encrypted at rest (AES-256, KMS-managed keys)
- Tamper-resistant and tamper-evident hardware
- Trusted Platform Module (TPM) for device integrity
- After data transfer, AWS performs software erasure per NIST standards
- Chain of custody tracking
- Snowmobile: GPS, alarm, video surveillance, optional armed security

## Common exam traps
- **Snowcone = small (8-14 TB)**, **Snowball Edge = medium (80 TB)**, **Snowmobile = massive (100 PB)**
- **Snowball Edge has COMPUTE capability** — it can run EC2 and Lambda at the edge, not just storage
- Snow Family is for when **network transfer is impractical** — the exam often asks "what's the fastest way to migrate 50 TB?"
- **Data transfer IN to AWS is free** using Snow devices
- The original "Snowball" (without "Edge") is **discontinued** — it's now Snowball Edge
- Snowmobile is for **10+ PB migrations** — below that, Snowball Edge is recommended

## Compare with

| Service | Difference |
|---------|-----------|
| AWS DataSync | DataSync transfers data *over the network*; Snow Family uses *physical devices* |
| AWS Transfer Family | Transfer Family uses *SFTP/FTPS over network*; Snow Family is *physical shipping* |
| S3 Transfer Acceleration | S3 TA speeds up *network uploads to S3*; Snow Family bypasses the network entirely |
| Direct Connect | Direct Connect is a *dedicated network link*; Snow Family is for *one-time large migrations* |

## Example scenario
A media company has 60 TB of archived video footage in their data center. Transferring over their 100 Mbps internet connection would take over 70 days. Instead, they order a Snowball Edge, load the data locally in 2 days, ship it to AWS, and the data is available in S3 within a week total.

## Quick memory hook
**"Snow Family = FedEx for Your Data"** — when the internet is too slow, ship it physically. Remember the sizes: **Snowcone (briefcase) → Snowball Edge (suitcase) → Snowmobile (truck)**.
