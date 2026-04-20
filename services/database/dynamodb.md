# Amazon DynamoDB

## What it is
Amazon DynamoDB is a fully managed, serverless NoSQL database that delivers single-digit millisecond performance at any scale. It supports key-value and document data models. DynamoDB handles capacity provisioning, patching, replication, and scaling automatically.

## Category
Database (NoSQL)

## Core use case
When a company needs a fast, flexible, serverless database for applications with high throughput and low latency requirements — gaming leaderboards, IoT data, session management, real-time bidding, mobile backends, or any workload with simple access patterns.

## Key features
- **Serverless** — no servers to manage, automatic scaling
- Single-digit millisecond latency at any scale
- Supports key-value and document data models
- **On-Demand capacity mode:** pay per read/write, automatic scaling
- **Provisioned capacity mode:** set read/write capacity units, optional Auto Scaling
- Global Tables for multi-Region, multi-active replication
- DynamoDB Streams for real-time change data capture
- Point-in-time recovery (PITR) — continuous backups for 35 days
- On-demand backup and restore
- DAX (DynamoDB Accelerator) for microsecond read latency (in-memory caching)
- Time to Live (TTL) for automatic item expiration
- Fine-grained access control via IAM
- Encryption at rest by default

## Pricing model
- **On-Demand:** Pay per read/write request (no capacity planning)
- **Provisioned:** Pay for read/write capacity units per hour (cheaper for predictable workloads)
- Storage: pay per GB/month
- Additional charges for streams, backups, global tables, DAX
- **Free Tier:** 25 GB storage, 25 WCU, 25 RCU (always free)

## Security/compliance angle
- Encryption at rest enabled by default (AWS managed key or customer-managed KMS key)
- Encryption in transit via HTTPS
- Fine-grained IAM access control (down to item/attribute level)
- VPC Endpoints for private access
- In the shared responsibility model, AWS manages: infrastructure, replication, patching, scaling
- Customer manages: data, table design, IAM policies, access patterns

## Common exam traps
- **DynamoDB is serverless** — unlike RDS, you don't choose an instance type
- **DynamoDB is NoSQL** — no SQL joins, no complex relational queries
- **DynamoDB ≠ RDS** — DynamoDB = NoSQL for simple access patterns; RDS = SQL for complex queries
- **DAX is NOT ElastiCache** — DAX is DynamoDB-specific caching; ElastiCache is general-purpose
- **Global Tables** = multi-Region replication; Multi-AZ is built in by default
- "Serverless database" in an exam question almost always means DynamoDB (or Aurora Serverless)

## Compare with
| Service | Difference |
|---------|-----------|
| **RDS** | Managed relational (SQL), requires instance sizing, supports complex queries |
| **Aurora** | High-performance relational DB, MySQL/PostgreSQL compatible, not NoSQL |
| **ElastiCache** | In-memory cache (Redis/Memcached), complements databases, not a primary store |
| **DocumentDB** | MongoDB-compatible document database, managed, not serverless by default |

## Example scenario
A mobile gaming company uses DynamoDB to store player scores and game state. With on-demand capacity mode, the database automatically scales during peak gaming hours and scales down during off-hours. DynamoDB Streams trigger a Lambda function to update the real-time leaderboard whenever a score changes.

## Quick memory hook
**"DynamoDB = Serverless NoSQL, single-digit ms latency, scales automatically, key-value store"**
