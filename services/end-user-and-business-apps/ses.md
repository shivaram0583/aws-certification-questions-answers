# Amazon SES (Simple Email Service)

## What it is
Amazon SES is a scalable, cost-effective email sending and receiving service built for developers and businesses. It handles transactional emails (order confirmations, password resets) and marketing emails (newsletters, promotions) at scale. It supports both SMTP and API-based sending with built-in email authentication.

## Category
Application Integration / End-User & Business Apps

## Core use case
Sending transactional and marketing emails at scale from applications with high deliverability and low cost.

## Key features
- **Email sending** — transactional and bulk marketing emails
- **Two sending methods:**
  - **SMTP interface** — use existing email infrastructure
  - **SES API** — programmatic sending from applications
- **Email receiving** — receive emails and trigger actions (Lambda, S3, SNS)
- **Email authentication:**
  - **SPF** (Sender Policy Framework)
  - **DKIM** (DomainKeys Identified Mail)
  - **DMARC** (Domain-based Message Authentication)
- **Dedicated IP addresses** — for reputation management
- **Sending statistics** — deliveries, bounces, complaints, opens, clicks
- **Suppression list** — automatically manage bounces and complaints
- **Templates** — reusable email templates with personalization
- **Configuration sets** — track email events and apply sending rules

## Pricing model
- **Pay per email sent** — $0.10 per 1,000 emails
- **Free tier**: 62,000 emails/month when sent from EC2
- Receiving emails: $0.10 per 1,000 emails
- Additional charges for dedicated IPs and attachments
- No upfront costs

## Security/compliance angle
- Email authentication (SPF, DKIM, DMARC) prevents spoofing
- TLS encryption for email in transit
- Dedicated IPs for sender reputation isolation
- Account-level suppression list to protect sender reputation
- IAM controls who can send emails
- Sandbox mode for new accounts (requires verification before production sending)

## Common exam traps
- **SES = EMAIL service** — when the exam asks about sending emails, think SES
- **SES ≠ SNS** — SES sends *emails*; SNS sends *notifications to multiple channels* (email is just one of many)
- SES can both **send AND receive** emails
- SES requires **domain or email verification** before sending
- **Sandbox mode** limits new accounts — must request production access for large-scale sending

## Compare with

| Service | Difference |
|---------|-----------|
| Amazon SNS | SNS sends *notifications across multiple channels*; SES is specifically for *email at scale* |
| Amazon Pinpoint | Pinpoint is for *multi-channel marketing campaigns* (email, SMS, push); SES is for *email sending/receiving* |
| Amazon WorkMail | WorkMail is *managed business email* (like Outlook); SES is for *programmatic email sending from apps* |

## Example scenario
Your e-commerce application needs to send order confirmation emails, shipping notifications, and password reset emails to customers. You integrate Amazon SES using the API, configure DKIM and SPF for your domain to improve deliverability, and use email templates for each type of notification. SES handles sending millions of emails per day while you track bounces and complaints in the sending statistics dashboard.

## Quick memory hook
**"SES = Email Cannon"** — fire off millions of emails at low cost. Think: *"Transactional + marketing emails. SMTP or API. Not SNS."*
