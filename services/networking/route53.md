# Amazon Route 53

## What it is
Amazon Route 53 is a highly available and scalable managed Domain Name System (DNS) web service. It translates domain names (like www.example.com) into IP addresses that computers use to connect. Route 53 also provides domain name registration and health checking capabilities. It is named after DNS port 53.

## Category
Networking & Content Delivery

## Core use case
Routing end users to your application by translating human-readable domain names into IP addresses, with optional domain registration and DNS health checks.

## Key features
- **Domain registration** — Register and manage domain names directly through Route 53
- **DNS resolution** — Translates domain names to IP addresses
- **Health checks** — Monitors the health of your resources and can trigger DNS failover
- **Routing policies:**
  - **Simple** — Route to a single resource (default)
  - **Weighted** — Split traffic by assigned weight (e.g., 70/30 split for A/B testing)
  - **Latency-based** — Route to the region with the lowest latency for the user
  - **Failover** — Active-passive failover; route to a standby if primary is unhealthy
  - **Geolocation** — Route based on the geographic location of the user
  - **Multivalue answer** — Return multiple healthy IPs (like simple routing with health checks)
  - **Geoproximity** — Route based on geographic location of users and resources (Traffic Flow only)
- **Alias records** — Route traffic to AWS resources (ELB, CloudFront, S3 website) without additional charges for DNS queries
- **Global service** — Not tied to a specific Region; operates from edge locations worldwide
- Supports both public and private hosted zones (private = within a VPC)

## Pricing model
- Pay per hosted zone per month
- Pay per million DNS queries
- Domain registration fees vary by domain extension (.com, .org, etc.)
- Alias queries to AWS resources (ELB, CloudFront, S3) are **free**
- Health checks have a monthly cost

## Security/compliance angle
- Supports DNSSEC (Domain Name System Security Extensions) for domain signing
- Integration with IAM for access control
- Private hosted zones keep DNS resolution within your VPC
- Logging via DNS query logging to CloudWatch Logs

## Common exam traps
- Route 53 is a **global** service, not regional
- **Alias records** are AWS-specific and free for queries to AWS resources — different from CNAME records
- Route 53 is **not** a load balancer — it performs DNS-level routing, not traffic distribution
- **Failover routing** requires health checks to work
- The name "Route 53" comes from **DNS port 53**, not from US Route 53
- Geolocation routing is based on **user location**, not resource location
- Route 53 can route to resources **outside** of AWS too

## Compare with

| Service | Difference |
|---------|------------|
| ELB | ELB distributes traffic at the application level across targets; Route 53 resolves domain names at the DNS level |
| CloudFront | CloudFront caches and delivers content from edge locations; Route 53 resolves DNS queries to direct users to the right endpoint |
| Global Accelerator | Global Accelerator uses the AWS global network to route traffic to optimal endpoints; Route 53 provides DNS-based routing |

## Example scenario
A company has web servers deployed in us-east-1 and eu-west-1. They want users in Europe to be directed to the EU servers and users in the US to be directed to the US servers. **Solution:** Use Route 53 with **geolocation routing policy** to route users based on their geographic location to the nearest regional deployment.

## Quick memory hook
**Route 53 = Phone Book of the Internet** — It translates names to numbers (domain names to IP addresses). Port 53 = DNS. Remember the routing policies: **S-W-L-F-G-M** (Simple, Weighted, Latency, Failover, Geolocation, Multivalue).
