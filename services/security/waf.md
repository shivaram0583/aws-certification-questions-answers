# AWS WAF

## What it is
AWS WAF (Web Application Firewall) is a **Layer 7 firewall** that protects web applications from common exploits like SQL injection, cross-site scripting (XSS), and bot traffic. You define rules to allow, block, or count web requests based on conditions you specify. It integrates directly with CloudFront, ALB, and API Gateway.

## Category
Security, Identity & Compliance — Application Protection

## Core use case
Filter and monitor HTTP/HTTPS traffic to protect web applications from common web exploits and bots.

## Key features
- **Web ACLs (Access Control Lists)** — contain rules that define what traffic to allow or block
- **Managed rule groups** — pre-built rules from AWS and AWS Marketplace sellers
- **Custom rules** — write your own rules for specific needs
- **Protection against:**
  - SQL injection
  - Cross-site scripting (XSS)
  - IP-based filtering (allow/block specific IPs)
  - Geo-based blocking (block traffic from specific countries)
  - Rate-based rules (block IPs exceeding request thresholds)
- **Bot Control** — identify and manage bot traffic
- **Works with:** CloudFront, Application Load Balancer (ALB), API Gateway, AppSync

## Pricing model
- **Pay-as-you-go** — no upfront commitments
- Charged per Web ACL, per rule, and per million requests inspected
- Managed rule group subscriptions may have additional costs

## Security/compliance angle
- Protects against OWASP Top 10 vulnerabilities
- Can be managed centrally across accounts using **AWS Firewall Manager**
- Logging via Amazon Kinesis Data Firehose, S3, or CloudWatch
- Real-time metrics and sampled request visibility

## Common exam traps
- WAF operates at **Layer 7 only** — it does NOT protect against Layer 3/4 DDoS (that's Shield)
- WAF works with **ALB**, not NLB (Network Load Balancer)
- WAF + Shield Advanced together provide comprehensive protection
- WAF is about **rules and filtering**; Shield is about **DDoS mitigation**
- Rate-based rules in WAF can help with basic DDoS-like scenarios at Layer 7

## Compare with

| Service | Difference |
|---------|------------|
| AWS Shield | Shield protects against DDoS attacks; WAF filters web traffic with custom rules |
| Security Groups | Security groups are Layer 3/4 instance-level firewalls; WAF is Layer 7 application-level |
| Network ACLs | NACLs are stateless Layer 3/4 subnet-level filters; WAF is stateful Layer 7 filtering |
| AWS Firewall Manager | Firewall Manager centrally manages WAF rules across multiple accounts |

## Example scenario
An online banking application uses AWS WAF on their ALB to block SQL injection attempts and XSS attacks. They also add a rate-based rule to block any IP that sends more than 2,000 requests per 5 minutes, and a geo-blocking rule to deny traffic from countries where they don't operate.

## Quick memory hook
**WAF = web traffic bouncer** — checks IDs (rules) at the door (Layer 7) and blocks the troublemakers (SQL injection, XSS, bad bots).
