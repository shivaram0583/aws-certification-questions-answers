# Amazon S3 Glacier

## What it is
Amazon S3 Glacier is a set of archival storage classes within Amazon S3, designed for long-term data retention at the lowest cost. Data is accessed infrequently and retrieval times range from milliseconds to hours depending on the class. Glacier classes are managed through the S3 API and console — they are S3 storage classes, not separate services.

## Category
Storage — Object Storage (Archival)

## Core use case
Long-term archival of data that must be retained for months, years, or decades — compliance records, backups, medical images, financial archives, media assets.

## Key features
- **Three Glacier storage classes:**
  - **S3 Glacier Instant Retrieval** — millisecond retrieval, for data accessed ~once per quarter; lowest cost among instant-access classes
  - **S3 Glacier Flexible Retrieval** (formerly "S3 Glacier") — retrieval in minutes to hours:
    - Expedited: 1–5 minutes
    - Standard: 3–5 hours
    - Bulk: 5–12 hours (cheapest)
  - **S3 Glacier Deep Archive** — lowest cost storage in AWS:
    - Standard: 12 hours
    - Bulk: 48 hours
- **S3 Lifecycle policies** — automatically transition objects from S3 Standard → IA → Glacier classes based on age
- **Vault Lock** — WORM (Write Once Read Many) compliance; once locked, the policy **cannot be changed or deleted** (ideal for regulatory requirements)
- **Encryption** — all data encrypted at rest by default
- **Durability** — 99.999999999% (11 nines), same as all S3 classes
- **Minimum storage duration charges:**
  - Instant Retrieval: 90 days
  - Flexible Retrieval: 90 days
  - Deep Archive: 180 days

## Pricing model
- Extremely low storage costs (Deep Archive as low as ~$1/TB-month)
- **Retrieval fees** — you pay per GB retrieved; faster retrieval = higher cost
- **Minimum storage duration charges** — deleting before the minimum period incurs pro-rated charges
- Lifecycle policies can automate transitions to optimize cost
- **Free Tier:** S3 free tier applies (5 GB S3 Standard; Glacier classes not included in free tier)

## Security/compliance angle
- **Vault Lock** — enforce WORM compliance for regulatory requirements (SEC, HIPAA, etc.)
- Once a Vault Lock policy is locked, it **cannot be altered or deleted** — even by the root account
- **Server-side encryption** enabled by default (SSE-S3, SSE-KMS, or SSE-C)
- **S3 Object Lock** — similar WORM capability at the object level
- **Access control** via IAM policies, bucket policies, and ACLs
- Ideal for data subject to legal hold or regulatory retention

## Common exam traps
- Glacier is **not a separate service** anymore — it's a set of **S3 storage classes**
- Know the **retrieval times**: Instant (ms), Flexible (min–hours), Deep Archive (12–48 hours)
- **Deep Archive is the cheapest** storage option in all of AWS
- If the question says "data needed within milliseconds" → Glacier **Instant** Retrieval (not Flexible or Deep Archive)
- If the question says "compliance/WORM/cannot be deleted" → **Vault Lock** or **Object Lock**
- **Minimum storage durations** — 90 days for Instant and Flexible, 180 days for Deep Archive
- Don't confuse retrieval speed with access frequency — Glacier Instant Retrieval has fast retrieval but is for infrequent access

## Compare with

| Feature | Glacier Instant | Glacier Flexible | Glacier Deep Archive | S3 Standard-IA |
|---|---|---|---|---|
| Retrieval time | Milliseconds | Minutes–hours | 12–48 hours | Milliseconds |
| Min storage | 90 days | 90 days | 180 days | 30 days |
| Cost (storage) | Low | Very low | Lowest | Moderate |
| Retrieval cost | Higher | Moderate | Low per GB | Moderate |
| Best for | Quarterly access | Annual access | Rarely accessed | Monthly access |

## Example scenario
> A hospital must store patient records for 7 years to comply with regulations. The data is rarely accessed but must be immutable once stored. → **S3 Glacier Deep Archive** with **Vault Lock** for WORM compliance and lowest storage cost.

## Quick memory hook
**Glacier = "Cold storage / archive."** Three tiers: **Instant** (ms), **Flexible** (min–hrs), **Deep Archive** (12–48 hrs, cheapest in AWS). Vault Lock = can't delete = compliance. Remember: 90/90/180 day minimums.
