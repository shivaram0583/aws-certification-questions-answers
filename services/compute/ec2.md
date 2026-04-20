# Amazon EC2 (Elastic Compute Cloud)

## What it is
Amazon EC2 provides resizable virtual servers (instances) in the cloud. You can launch instances with different operating systems, instance types, and configurations. It gives you full control over the computing resources and lets you scale capacity up or down within minutes.

## Category
Compute

## Core use case
When a company needs virtual servers with full control over the OS, networking, and storage — e.g., hosting web applications, running backend services, or processing data workloads.

## Key features
- Choose from hundreds of instance types (general purpose, compute-optimized, memory-optimized, storage-optimized, accelerated computing)
- Multiple pricing models: On-Demand, Reserved, Spot, Savings Plans, Dedicated Hosts
- Supports Linux, Windows, macOS
- Elastic IP addresses for static public IPs
- Instance store (ephemeral) and EBS (persistent) storage
- Placement groups for networking performance
- User data scripts for bootstrap configuration
- AMI (Amazon Machine Image) for launching pre-configured instances
- Security groups for instance-level firewall
- Auto Scaling to adjust capacity automatically

## Pricing model
- **On-Demand:** Pay per second (Linux) or per hour (Windows), no commitment
- **Reserved Instances:** 1 or 3-year commitment, up to 72% discount
- **Spot Instances:** Bid on spare capacity, up to 90% discount, can be interrupted
- **Savings Plans:** Commit to $/hr usage for 1 or 3 years, flexible across instance types
- **Dedicated Hosts:** Physical server dedicated to you, for licensing or compliance
- **Free Tier:** 750 hours/month of t2.micro or t3.micro for 12 months

## Security/compliance angle
- Security groups act as virtual firewalls at the instance level
- Key pairs for SSH access (customer manages the private key)
- IAM roles can be attached to instances (no hardcoded credentials)
- Encryption of EBS volumes at rest using KMS
- Customer is responsible for OS patching, application updates, and firewall configuration
- AWS is responsible for the underlying hypervisor and physical hardware

## Common exam traps
- **EC2 vs Lambda:** EC2 = you manage the server; Lambda = serverless, no server management
- **EC2 vs Elastic Beanstalk:** EC2 = IaaS, you configure everything; Beanstalk = PaaS, handles deployment
- **Spot vs Reserved:** Spot = interruptible, best for fault-tolerant; Reserved = guaranteed, best for steady-state
- **EBS is NOT instance store** — EBS persists after instance stop; instance store data is lost on stop/terminate
- OS patching on EC2 is the **customer's** responsibility (not AWS)

## Compare with
| Service | Difference |
|---------|-----------|
| **Lambda** | Serverless, event-driven, no instance management, pay per request |
| **Elastic Beanstalk** | PaaS layer on top of EC2, handles deployment/scaling |
| **Lightsail** | Simplified EC2 with bundled pricing for small apps |
| **Fargate** | Serverless containers, no EC2 instance management |

## Example scenario
A startup needs to run a web application with fluctuating traffic. They use EC2 On-Demand instances for development and Spot Instances for batch processing jobs that can tolerate interruption. For their production database server, they use Reserved Instances to save costs over a 1-year commitment.

## Quick memory hook
**"EC2 = Elastic Compute Cloud = Your virtual server, your rules, your responsibility to patch"**
