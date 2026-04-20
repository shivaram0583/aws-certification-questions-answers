# Amazon VPC (Virtual Private Cloud)

## What it is
Amazon VPC lets you create a logically isolated virtual network within AWS where you launch AWS resources. You have full control over your networking environment — IP address ranges, subnets, route tables, internet gateways, and network security. Every AWS account comes with a default VPC in each Region.

## Category
Networking

## Core use case
When a company needs to define its own private network in AWS, control traffic flow, isolate resources, connect securely to on-premises networks, or enforce network security rules.

## Key features
- **Subnets:** Public (internet-accessible) and private (internal only)
- **Internet Gateway (IGW):** Enables internet access for public subnets
- **NAT Gateway:** Allows private subnet resources to access the internet (outbound only)
- **Route Tables:** Control traffic routing between subnets and gateways
- **Security Groups:** Stateful, instance-level firewall (allow rules only)
- **Network ACLs (NACLs):** Stateless, subnet-level firewall (allow and deny rules)
- **VPC Peering:** Connect two VPCs privately (non-transitive)
- **VPC Endpoints:** Private access to AWS services without internet (Gateway and Interface endpoints)
- **Flow Logs:** Capture network traffic information
- **Transit Gateway:** Hub-and-spoke connectivity for multiple VPCs
- Elastic IP addresses, Elastic Network Interfaces (ENI)

## Pricing model
- VPC itself is **free**
- Charges for: NAT Gateway (per hour + per GB), VPC Endpoints (Interface type), VPN connections, data transfer between AZs/Regions
- VPC Peering data transfer is charged
- Internet Gateway is free; data transfer out to the internet is charged

## Security/compliance angle
- **Security Groups and NACLs** provide layered network security
- VPC enables **network isolation** — resources in a VPC are not accessible from outside unless explicitly configured
- **VPC Flow Logs** can be sent to CloudWatch Logs or S3 for auditing
- **Private subnets** keep databases and backend services away from direct internet access
- Customer is responsible for all VPC configuration (subnets, routing, security rules)

## Common exam traps
- **Security Groups are stateful** — if you allow inbound, return traffic is automatically allowed
- **NACLs are stateless** — you must explicitly allow both inbound AND outbound
- **VPC Peering is NOT transitive** — if VPC A peers with B and B peers with C, A cannot talk to C through B
- **NAT Gateway vs Internet Gateway:** NAT = private subnet outbound access; IGW = public subnet internet access
- **Default VPC exists** — every Region has one with public subnets and an internet gateway
- **VPC Endpoints** allow private access to S3 and DynamoDB without going through the internet

## Compare with
| Service | Difference |
|---------|-----------|
| **Direct Connect** | Dedicated physical connection from on-premises to AWS (not through internet) |
| **VPN** | Encrypted connection over the internet between on-premises and VPC |
| **Transit Gateway** | Central hub connecting multiple VPCs and on-premises networks |
| **CloudFront** | CDN for content delivery, not network isolation |

## Example scenario
A company sets up a VPC with two public subnets (for web servers behind an Application Load Balancer) and two private subnets (for database instances). A NAT Gateway in a public subnet allows the private instances to download software updates. Security groups restrict database access to only the web server instances.

## Quick memory hook
**"VPC = Your private network in AWS — subnets, gateways, security groups, NACLs"**
