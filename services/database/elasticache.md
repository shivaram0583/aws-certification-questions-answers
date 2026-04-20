# Amazon ElastiCache

## What it is
Amazon ElastiCache is a fully managed in-memory caching service that supports two open-source engines: **Redis** and **Memcached**. It sits between your application and your database, caching frequently accessed data in memory for microsecond-level response times. This dramatically reduces load on your backend databases (RDS, Aurora, DynamoDB).

## Category
Database — In-Memory Cache

## Core use case
Reducing database read load and improving application response times by caching frequently accessed data in memory — session stores, leaderboards, real-time analytics, API response caching.

## Key features
- **Two engines:**
  - **Redis** — advanced features: data persistence, replication, Multi-AZ with failover, pub/sub, sorted sets, geospatial support
  - **Memcached** — simpler, multi-threaded, horizontal scaling; no persistence or replication
- **Microsecond latency** — in-memory access is orders of magnitude faster than disk-based databases
- **Fully managed** — AWS handles patching, monitoring, failover, backups (Redis)
- **Multi-AZ** — Redis supports automatic failover with read replicas
- **Scaling:**
  - Redis: read replicas (up to 5 per shard), cluster mode for sharding
  - Memcached: add/remove nodes for horizontal scaling
- **Security:** VPC isolation, encryption at rest and in transit, IAM/Redis AUTH
- **Use cases:** caching, session management, real-time leaderboards, pub/sub messaging (Redis), rate limiting

## Pricing model
- Pay per **node hour** based on node type (instance size)
- **On-demand** or **Reserved Nodes** (1- or 3-year commitments for savings)
- **Data transfer** charges apply
- **Backup storage** (Redis) — free up to total cluster size; additional charged per GB
- **No free tier** for ElastiCache

## Security/compliance angle
- **VPC isolation** — deployed within your VPC, controlled by security groups
- **Encryption at rest** using AWS KMS (Redis only)
- **Encryption in transit** using TLS (Redis only)
- **Redis AUTH** — password-based access control
- **IAM-based authentication** for Redis (newer feature)
- Memcached has more limited security (no encryption at rest, no persistence)
- Not directly internet-accessible — access only from within VPC

## Common exam traps
- ElastiCache is for **caching**, NOT a primary database — it supplements RDS/DynamoDB
- Know the **Redis vs. Memcached** differences (Redis = advanced/persistent, Memcached = simple/multi-threaded)
- If question asks about **reducing database read load** or **improving read performance** → ElastiCache
- Don't confuse with **DAX** (DynamoDB Accelerator) — DAX is specifically for DynamoDB caching; ElastiCache is general-purpose
- ElastiCache is **NOT serverless** (you choose node types) — requires capacity planning
- **Redis** supports persistence and backups; **Memcached does NOT** — if data must survive restarts, use Redis
- ElastiCache stores data **in memory** — data is lost if nodes fail (unless Redis with persistence/replication)

## Compare with

| Feature | ElastiCache (Redis) | ElastiCache (Memcached) | DAX | DynamoDB |
|---|---|---|---|---|
| Type | In-memory cache | In-memory cache | DynamoDB cache | NoSQL DB |
| Latency | Microseconds | Microseconds | Microseconds | Single-digit ms |
| Persistence | Optional | No | No (cache) | Yes |
| Multi-AZ | Yes | No | Yes | Yes |
| Use with | Any DB | Any DB | DynamoDB only | N/A (it IS the DB) |
| Data structures | Strings, lists, sets, sorted sets, hashes | Simple key-value | Key-value (DDB items) | Key-value, document |
| Encryption | Yes (rest + transit) | Transit only | Yes | Yes |

## Example scenario
> An e-commerce application backed by Amazon RDS is experiencing slow read performance during peak hours due to high query volume. The same product data is read repeatedly. → **Amazon ElastiCache (Redis)** — cache frequently read product data in memory to reduce RDS load and achieve microsecond response times.

## Quick memory hook
**ElastiCache = "In-memory speed boost."** Redis (feature-rich, persistent) or Memcached (simple, multi-threaded). Sits in front of your DB. If "reduce database load" or "improve read performance" → ElastiCache. DynamoDB-specific? → DAX instead.
