# AWS Auto Scaling

## What it is
AWS Auto Scaling automatically adjusts the number of compute resources based on demand. It ensures you have the right amount of capacity — scaling out (adding instances) when demand increases and scaling in (removing instances) when demand drops. This improves availability and reduces costs.

## Category
Management & Governance / Compute

## Core use case
Automatically adjusting capacity to maintain performance and minimize costs based on real-time demand.

## Key features
- **EC2 Auto Scaling Groups** — automatically add or remove EC2 instances
- **Scaling policies:**
  - **Target Tracking** — maintain a specific metric (e.g., keep CPU at 50%)
  - **Step Scaling** — scale based on CloudWatch alarm thresholds
  - **Simple Scaling** — add/remove a fixed number based on an alarm
  - **Scheduled Scaling** — scale at specific times (e.g., business hours)
- **Launch Templates** — define instance configuration (AMI, instance type, security groups)
- **Multi-service scaling** — works with EC2, ECS, DynamoDB, Aurora, and more
- **Predictive Scaling** — uses ML to forecast traffic and pre-scale
- **Health checks** — automatically replaces unhealthy instances
- **Minimum, maximum, and desired capacity** settings

## Pricing model
- **Auto Scaling itself is FREE**
- You pay only for the AWS resources launched (EC2 instances, etc.)
- No additional charge for the scaling feature

## Security/compliance angle
- Launch templates can enforce security configurations (specific AMIs, security groups)
- Auto-replacement of unhealthy instances improves availability
- Integrates with IAM for access control
- Ensures capacity meets compliance requirements for availability

## Common exam traps
- **Auto Scaling is FREE** — you pay for the resources, not the scaling
- **Auto Scaling ≠ Elastic Load Balancing** — Auto Scaling adjusts *capacity*; ELB *distributes traffic*. They work together but are separate services
- **Scaling OUT ≠ Scaling UP** — scaling out = adding more instances (horizontal); scaling up = using a bigger instance (vertical). Auto Scaling does *horizontal* scaling
- Launch *Templates* are the modern replacement for Launch *Configurations* (legacy)
- Auto Scaling can work with MULTIPLE services, not just EC2

## Compare with

| Service | Difference |
|---------|-----------|
| Elastic Load Balancing (ELB) | ELB *distributes traffic* across instances; Auto Scaling *adjusts the number* of instances. Often used together |
| EC2 | EC2 provides the instances; Auto Scaling *manages how many* instances run |
| AWS Lambda | Lambda scales *automatically per request* (serverless); Auto Scaling manages *instance-based* scaling |
| DynamoDB Auto Scaling | DynamoDB has its own auto scaling for read/write capacity; AWS Auto Scaling can manage it centrally |

## Example scenario
Your e-commerce website gets 10x traffic during Black Friday sales. You configure an Auto Scaling group with a minimum of 2 instances, desired of 4, and maximum of 20. With a target tracking policy set to maintain 60% CPU utilization, Auto Scaling automatically adds instances as traffic spikes and removes them when traffic subsides.

## Quick memory hook
**"Auto Scaling = Elastic Workforce"** — it hires (scales out) when busy and sends workers home (scales in) when quiet. Think: *"Right size, right time, right cost."*
