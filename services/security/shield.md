# AWS Shield

## What it is
AWS Shield is a managed **DDoS (Distributed Denial of Service) protection** service. It comes in two tiers: **Standard** (free, automatic) and **Advanced** (paid, enhanced protection). Shield protects your AWS resources from volumetric, state-exhaustion, and application-layer DDoS attacks.

## Category
Security, Identity & Compliance — DDoS Protection

## Core use case
Protect AWS applications and infrastructure from DDoS attacks at network and application layers.

## Key features
- **Shield Standard (Free)**
  - Automatically enabled for all AWS accounts
  - Protects against Layer 3 (network) and Layer 4 (transport) attacks
  - Always-on detection and inline mitigation
- **Shield Advanced ($3,000/month)**
  - Layer 7 (application) protection
  - 24/7 access to the **DDoS Response Team (DRT)**
  - **Cost protection** — credits for scaling charges caused by DDoS attacks
  - Enhanced detection with near real-time visibility
  - Integrates with **CloudFront**, **ELB**, **Route 53**, **Global Accelerator**, **Elastic IP**
  - Health-based detection for faster, more accurate response

## Pricing model
- **Standard** — free, automatic for all AWS customers
- **Advanced** — $3,000/month per organization + data transfer fees
  - 1-year commitment required
  - Includes cost protection against DDoS-related scaling

## Security/compliance angle
- Shield Standard is always on — no action needed to enable basic DDoS protection
- Shield Advanced provides detailed attack diagnostics and metrics
- DRT team can help you write WAF rules during an attack (Advanced only)
- Advanced integrates with AWS WAF at no extra WAF cost

## Common exam traps
- Shield **Standard is free and automatic** — every AWS account already has it
- Shield protects against **DDoS only**, not SQL injection or XSS (that's WAF)
- Shield Advanced includes **cost protection** — AWS credits you for scale-up costs during an attack
- Don't confuse Shield (DDoS) with WAF (application-layer firewall rules)
- Shield Advanced is **$3,000/month** — exam may test whether you know the cost tier

## Compare with

| Service | Difference |
|---------|------------|
| AWS WAF | WAF filters Layer 7 traffic with rules (SQL injection, XSS); Shield protects against DDoS attacks |
| Amazon GuardDuty | GuardDuty detects threats via log analysis; Shield actively mitigates DDoS attacks |
| AWS Firewall Manager | Firewall Manager centrally manages WAF and Shield Advanced policies across accounts |

## Example scenario
A global e-commerce company uses Shield Advanced on their CloudFront distribution and ALB to protect against large-scale DDoS attacks. During a volumetric attack, Shield Advanced automatically mitigates the traffic and the DRT helps fine-tune WAF rules. AWS credits the company for the spike in data transfer costs.

## Quick memory hook
**Shield = DDoS bodyguard** — Standard is free (Layer 3/4), Advanced is paid (Layer 7 + DRT + cost protection).
