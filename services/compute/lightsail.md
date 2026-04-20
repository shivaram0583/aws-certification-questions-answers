# Amazon Lightsail

## What it is
Amazon Lightsail is a simplified virtual server service with fixed, predictable monthly pricing. It bundles compute, storage, and networking into easy-to-understand plans. It's designed for small businesses, developers, and students who want a simple alternative to EC2 without the complexity of configuring individual AWS services.

## Category
Compute

## Core use case
Running simple websites, web applications, and small projects with predictable, bundled pricing and minimal AWS complexity.

## Key features
- **Virtual servers (instances)** — Linux and Windows options
- **Pre-configured blueprints:**
  - WordPress, LAMP, Node.js, Joomla, Magento, Drupal, and more
  - OS-only: Amazon Linux, Ubuntu, Debian, Windows Server
- **Bundled pricing** — compute, SSD storage, data transfer included in one price
- **Managed databases** — MySQL, PostgreSQL (separate from instances)
- **Block and object storage** — attachable SSD disks and Lightsail-managed S3 buckets
- **Static IPs** — free when attached to an instance
- **Load balancers** — distribute traffic across instances with free SSL/TLS certificates
- **Snapshots** — manual and automatic backups of instances and disks
- **Container services** — deploy containers without managing infrastructure
- **CDN distributions** — built-in CDN (uses CloudFront under the hood)
- **DNS management** — built-in DNS zone management

## Pricing model
- **Fixed monthly pricing** starting at $3.50/month (Linux) or $8/month (Windows)
- Bundles include CPU, RAM, SSD storage, and data transfer allowance
- Overage charges for exceeding data transfer limits
- Highly predictable — no surprise bills
- Free tier: 3 months free on select plans

## Security/compliance angle
- Built-in firewall to manage ports and protocols
- Free SSL/TLS certificates with load balancers
- Automatic snapshots for data protection
- IAM integration for access control
- Uses the same underlying infrastructure as EC2

## Common exam traps
- **Lightsail = simple, fixed pricing** — when exam mentions "simple website" or "predictable pricing," think Lightsail
- **Lightsail ≠ EC2** — Lightsail is *simplified with bundles*; EC2 offers *full flexibility and configuration*
- Lightsail runs on AWS infrastructure but **hides the complexity**
- **Not for enterprise/complex workloads** — it's for simple projects
- Lightsail can be upgraded to EC2 if needs grow (export snapshots)

## Compare with

| Service | Difference |
|---------|-----------|
| Amazon EC2 | EC2 offers *full control and flexibility*; Lightsail offers *simplicity and fixed pricing* |
| Elastic Beanstalk | Beanstalk *deploys and manages applications*; Lightsail is a *simple virtual server with bundles* |
| AWS Lambda | Lambda is *serverless (no servers)*; Lightsail is *simple virtual servers* |
| DigitalOcean/Linode | Lightsail is AWS's answer to *simple cloud providers*; same concept, AWS ecosystem |

## Example scenario
A freelance developer wants to host a WordPress blog. Instead of configuring EC2, VPC, EBS, security groups, and an Elastic IP individually, they launch a Lightsail instance with the WordPress blueprint for $5/month. It includes 40 GB SSD, 2 TB data transfer, and takes about 5 minutes to set up.

## Quick memory hook
**"Lightsail = Easy Button for AWS"** — simple servers, fixed price, pre-built blueprints. Think: *"Small project? Simple? Predictable price? Lightsail."*
