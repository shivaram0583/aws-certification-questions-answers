# Elastic Load Balancing (ELB)

## What it is
Elastic Load Balancing automatically distributes incoming application traffic across multiple targets (EC2 instances, containers, IP addresses, Lambda functions) in one or more Availability Zones. It ensures high availability and fault tolerance by routing traffic only to healthy targets. ELB scales automatically to handle varying traffic loads.

## Category
Networking & Content Delivery

## Core use case
Distributing incoming traffic across multiple targets to ensure no single resource is overwhelmed, improving application availability and fault tolerance.

## Key features
- **Three load balancer types:**
  - **Application Load Balancer (ALB)** — Layer 7 (HTTP/HTTPS), content-based routing, path-based and host-based routing
  - **Network Load Balancer (NLB)** — Layer 4 (TCP/UDP/TLS), ultra-low latency, millions of requests per second
  - **Classic Load Balancer (CLB)** — Legacy, supports both Layer 4 and Layer 7 (not recommended for new applications)
- Health checks to monitor target health and route traffic only to healthy targets
- Cross-zone load balancing — distributes traffic evenly across all registered targets in all enabled AZs
- SSL/TLS termination — offload encryption/decryption from your application
- Sticky sessions (session affinity) — route requests from the same client to the same target
- Integration with Auto Scaling Groups for automatic scaling
- Integration with AWS Certificate Manager (ACM) for SSL certificates
- Connection draining (deregistration delay) — allows in-flight requests to complete before deregistering a target

## Pricing model
- Pay for each hour (or partial hour) the load balancer is running
- Pay for the amount of data processed (Load Balancer Capacity Units for ALB/NLB)
- No upfront costs, no minimum fees

## Security/compliance angle
- Integrated with AWS Certificate Manager for HTTPS/TLS
- Security groups can be attached to ALB and CLB to control inbound/outbound traffic
- NLB supports static IP addresses and Elastic IPs
- Access logs can be stored in S3 for auditing
- Integrates with AWS WAF (ALB only) for web application firewall protection

## Common exam traps
- **ALB vs NLB** — ALB is Layer 7 (HTTP/HTTPS), NLB is Layer 4 (TCP/UDP). If the question mentions "ultra-low latency" or "millions of requests," think NLB
- **CLB is legacy** — AWS recommends ALB or NLB for new applications
- ELB is a **regional** service, not global — it operates within a single Region but can span multiple AZs
- ELB does **not** replace Auto Scaling — they work together (ELB distributes traffic, Auto Scaling adjusts capacity)
- ALB can route to **Lambda functions**, not just EC2

## Compare with

| Service | Difference |
|---------|------------|
| CloudFront | CloudFront is a CDN (caches content at edge locations globally); ELB distributes traffic across targets within a Region |
| Route 53 | Route 53 is a DNS service for domain resolution and routing policies; ELB distributes traffic at the application/transport level |
| Auto Scaling | Auto Scaling adjusts the number of instances; ELB distributes traffic across those instances |
| Global Accelerator | Global Accelerator routes traffic through the AWS global network to optimal endpoints; ELB works within a Region |

## Example scenario
A company runs a web application on multiple EC2 instances across two Availability Zones. They want to ensure users are always directed to a healthy instance and that traffic is evenly distributed. **Solution:** Place an Application Load Balancer in front of the EC2 instances and configure health checks. Combine with an Auto Scaling Group to automatically add or remove instances based on demand.

## Quick memory hook
**ELB = Traffic Cop** — It directs incoming traffic to healthy servers. ALB = smart (Layer 7, understands HTTP), NLB = fast (Layer 4, ultra-low latency), CLB = old (legacy, don't pick for new apps).
