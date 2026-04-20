# AWS Direct Connect

## What it is
AWS Direct Connect is a dedicated, private network connection from your on-premises data center to AWS. It bypasses the public internet entirely, providing consistent network performance, lower latency, and higher bandwidth. Setting up Direct Connect typically takes **weeks to months** because it involves physical infrastructure provisioning.

## Category
Networking & Content Delivery

## Core use case
Establishing a reliable, high-bandwidth, low-latency private connection between your on-premises environment and AWS when consistent network performance is critical.

## Key features
- **Dedicated private connection** — Does not traverse the public internet
- **Consistent latency** — Predictable network performance unlike internet-based connections
- **High bandwidth** — Supports 1 Gbps, 10 Gbps, and 100 Gbps dedicated connections
- **Hosted connections** — Available at lower capacities (50 Mbps to 10 Gbps) through AWS Direct Connect Partners
- **Reduced data transfer costs** — Lower per-GB data transfer rates compared to internet-based transfer
- Connects to all AWS services (VPC, S3, etc.)
- Can establish **private virtual interfaces** (access VPC) and **public virtual interfaces** (access public AWS services like S3)
- Supports **Link Aggregation Groups (LAG)** — Bundle multiple connections for increased bandwidth
- Can be paired with **VPN** for encrypted backup connection (Direct Connect itself is **not encrypted** by default)
- **Long setup time** — Takes weeks to months to provision (physical infrastructure required)

## Pricing model
- Pay per port hour (based on connection speed and location)
- Pay per GB of data transferred out
- Lower data transfer rates compared to internet-based transfer
- No upfront costs for on-demand connections (but physical setup time applies)

## Security/compliance angle
- Traffic does **not** travel over the public internet — private connection
- **Not encrypted by default** — Use VPN over Direct Connect or MACsec encryption for encryption
- Useful for compliance requirements that mandate private connectivity
- Supports IEEE 802.1Q VLANs for network isolation
- Can access VPC resources via private virtual interfaces

## Common exam traps
- Direct Connect is **not encrypted** by default — if the question asks for encryption, you need VPN on top of Direct Connect
- Takes **weeks/months** to set up — if the question asks for a quick connection, Direct Connect is the wrong answer (use VPN instead)
- Direct Connect is for **on-premises to AWS** connectivity — not for VPC-to-VPC connections
- Direct Connect does **not** go over the internet — this is the key differentiator from VPN
- It provides **consistent** latency, not necessarily the lowest possible latency

## Compare with

| Service | Difference |
|---------|------------|
| AWS VPN (Site-to-Site) | VPN goes over the public internet (encrypted); Direct Connect is a dedicated private connection (not encrypted by default). VPN is quick to set up; Direct Connect takes weeks |
| VPC Peering | VPC Peering connects two VPCs within AWS; Direct Connect connects on-premises to AWS |
| Transit Gateway | Transit Gateway connects multiple VPCs and on-premises networks; Direct Connect is the physical link from on-premises to AWS |

## Example scenario
A financial services company needs to transfer large volumes of sensitive data between their on-premises data center and AWS daily. They require consistent, low-latency performance and the data must not traverse the public internet. **Solution:** Set up an AWS Direct Connect connection for a dedicated private link, and add a VPN connection on top for encryption of data in transit.

## Quick memory hook
**Direct Connect = Private Highway** — A dedicated road from your data center to AWS that never touches the public internet. Remember: **Slow to set up (weeks), fast to use, not encrypted by default.** If the exam asks "dedicated" or "private physical connection" → Direct Connect.
