# AWS VPN

## What it is
AWS VPN provides encrypted connections between your on-premises network (or client devices) and your AWS VPCs over the public internet. It offers two services: **Site-to-Site VPN** (connects your on-premises network to a VPC) and **Client VPN** (allows individual users to connect to AWS or on-premises resources). It is quick to set up compared to Direct Connect.

## Category
Networking & Content Delivery

## Core use case
Establishing a secure, encrypted connection between your on-premises data center or remote users and AWS resources over the public internet, when you need connectivity quickly and at lower cost.

## Key features
- **AWS Site-to-Site VPN:**
  - Encrypted IPsec tunnel over the public internet
  - Connects your on-premises network to a VPC
  - Uses a **Virtual Private Gateway** (VGW) on the AWS side and a **Customer Gateway** (CGW) on your side
  - Two tunnels per connection for redundancy
  - Can be set up in **minutes to hours**
  - Supports static and dynamic (BGP) routing
- **AWS Client VPN:**
  - Managed OpenVPN-based service
  - Allows individual remote users to connect to AWS or on-premises resources
  - Supports certificate-based and Active Directory authentication
  - Scales automatically based on number of connected users
- **Encrypted by default** — All traffic is encrypted using IPsec (Site-to-Site) or TLS (Client VPN)
- Can run over Direct Connect for a private + encrypted connection (VPN over Direct Connect)
- Lower cost than Direct Connect but with **variable latency** (depends on internet conditions)

## Pricing model
- **Site-to-Site VPN:** Pay per VPN connection hour + data transfer out charges
- **Client VPN:** Pay per client connection hour + subnet association hour
- No upfront costs
- Significantly cheaper than Direct Connect

## Security/compliance angle
- **Encrypted by default** — IPsec encryption for Site-to-Site, TLS for Client VPN
- All traffic is encrypted end-to-end over the public internet
- Supports multi-factor authentication (MFA) for Client VPN
- Integration with AWS CloudWatch for monitoring
- Customer Gateway device must support IPsec

## Common exam traps
- VPN goes over the **public internet** — it's encrypted but still uses the internet (variable latency)
- VPN is **quick to set up** (minutes/hours) vs Direct Connect (weeks/months) — if the exam says "immediately" or "quickly," think VPN
- VPN provides **encrypted** connectivity by default — unlike Direct Connect
- **Site-to-Site VPN ≠ Client VPN** — Site-to-Site connects networks; Client VPN connects individual users
- VPN can be used **with** Direct Connect as a backup or for encryption on top of the private connection
- Latency is **variable** because traffic traverses the public internet

## Compare with

| Service | Difference |
|---------|------------|
| Direct Connect | Direct Connect is a dedicated private physical connection (not encrypted by default, weeks to set up); VPN is encrypted over the public internet (quick to set up, variable latency) |
| VPC Peering | VPC Peering connects two VPCs within AWS; VPN connects on-premises to AWS |
| Transit Gateway | Transit Gateway can aggregate multiple VPN connections and Direct Connect; VPN is a single connection type |
| Client VPN vs Site-to-Site VPN | Site-to-Site connects entire networks; Client VPN connects individual users/devices |

## Example scenario
A startup needs to securely connect their small office network to their AWS VPC immediately while they evaluate a longer-term Direct Connect setup. **Solution:** Set up an AWS Site-to-Site VPN connection. It can be provisioned within hours, provides encrypted connectivity over the internet, and can serve as a bridge until Direct Connect is ready — and then as a backup connection.

## Quick memory hook
**VPN = Encrypted Shortcut through the Internet** — Quick to set up, encrypted, but uses the public internet so latency varies. Remember: **VPN = Fast setup + Encrypted + Internet + Variable latency.** If the exam asks "quick," "encrypted," or "over the internet" → VPN. If it asks "dedicated" or "private" → Direct Connect.
