# Amazon CloudFront

## What it is
Amazon CloudFront is a fast content delivery network (CDN) service that securely delivers data, videos, applications, and APIs to users worldwide with low latency and high transfer speeds. It caches content at 400+ edge locations globally.

## Category
Networking (Content Delivery)

## Core use case
When a company needs to deliver web content (static files, videos, APIs) to users around the world with low latency — reducing the load on origin servers and improving user experience.

## Key features
- **400+ Edge Locations** worldwide for content caching
- Supports static and dynamic content delivery
- Origin types: S3 bucket, EC2 instance, Elastic Load Balancer, custom HTTP server
- **Origin Access Control (OAC)** to restrict S3 access to CloudFront only
- HTTPS support with AWS Certificate Manager (free SSL/TLS certificates)
- Lambda@Edge and CloudFront Functions for edge computing
- Field-level encryption for sensitive data
- Real-time logs and standard logs
- Geo-restriction (allow/block content by country)
- Cache invalidation to force content refresh
- Signed URLs and signed cookies for private content
- Integration with Shield and WAF for DDoS/web attack protection

## Pricing model
- Pay for data transfer out to the internet and HTTP/HTTPS requests
- Free data transfer from origin to CloudFront (within AWS)
- Regional pricing varies (North America/Europe cheapest)
- Free SSL certificates via ACM
- **Free Tier:** 1 TB data transfer out, 10 million HTTP/HTTPS requests per month (always free — 12 months)

## Security/compliance angle
- Integrated with AWS Shield Standard (free DDoS protection)
- Works with AWS WAF for Layer 7 protection
- HTTPS everywhere (viewer-to-edge and edge-to-origin)
- Signed URLs/cookies for restricting content access
- Origin Access Control ensures S3 content is only accessible through CloudFront
- CloudFront is a **global** service

## Common exam traps
- **CloudFront is not just for S3** — it can serve content from any HTTP origin
- **CloudFront is a CDN, not a DNS service** — Route 53 is DNS
- **Edge locations ≠ Regions or AZs** — edge locations are separate, there are far more of them
- **CloudFront caches content** — updating origin content doesn't immediately update the cache (use invalidation)
- **CloudFront + S3** is the typical pattern for static website delivery

## Compare with
| Service | Difference |
|---------|-----------|
| **S3** | Storage origin; CloudFront caches and delivers S3 content globally |
| **Route 53** | DNS service for domain resolution, not content delivery |
| **Global Accelerator** | Improves availability and performance at network layer, not caching |
| **ElastiCache** | In-memory caching for application data, not content delivery to users |

## Example scenario
A company hosts its static website files in S3 and uses CloudFront to cache and deliver the content globally. Users in Asia, Europe, and North America all experience low-latency page loads because CloudFront serves content from the nearest edge location. AWS WAF is attached to the CloudFront distribution to block SQL injection attacks.

## Quick memory hook
**"CloudFront = CDN — cache content at 400+ edge locations for low-latency global delivery"**
