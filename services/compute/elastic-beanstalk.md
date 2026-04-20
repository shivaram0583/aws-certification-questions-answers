# AWS Elastic Beanstalk

## What it is
AWS Elastic Beanstalk is a Platform as a Service (PaaS) that allows you to quickly deploy and manage applications without worrying about the underlying infrastructure. You upload your code, and Beanstalk automatically handles capacity provisioning, load balancing, auto-scaling, and application health monitoring.

## Category
Compute (PaaS)

## Core use case
When a developer wants to deploy web applications quickly without managing servers, load balancers, or auto-scaling configurations — just upload code and Beanstalk handles the rest.

## Key features
- Supports Java, .NET, PHP, Node.js, Python, Ruby, Go, and Docker
- Automatically provisions EC2, ELB, Auto Scaling, RDS
- You retain full control over underlying resources
- Multiple environment tiers (web server, worker)
- Environment cloning and swapping for blue/green deployments
- Health monitoring and dashboards
- Rolling updates and immutable deployments

## Pricing model
- **Elastic Beanstalk itself is free**
- You pay only for the underlying resources (EC2, ELB, RDS, etc.)

## Security/compliance angle
- Runs on EC2 — inherits VPC, security group, and IAM configurations
- AWS manages platform updates; customer manages application code and data
- Supports HTTPS via ACM integration

## Common exam traps
- **Beanstalk is NOT serverless** — it provisions EC2 instances underneath
- **Beanstalk vs CloudFormation:** Beanstalk = PaaS for apps; CloudFormation = IaC for any resource
- **Beanstalk vs Lambda:** Beanstalk = full app deployment; Lambda = individual functions
- You still have access to and can customize the underlying resources

## Compare with
| Service | Difference |
|---------|-----------|
| **EC2** | IaaS — you manage everything; Beanstalk is abstracted |
| **Lambda** | Serverless functions; Beanstalk is full app deployment |
| **CloudFormation** | IaC templates for any AWS resource; Beanstalk is app-focused PaaS |
| **Lightsail** | Simplified VPS; Beanstalk is automated app deployment |

## Example scenario
A developer builds a Node.js web application and wants to deploy it quickly. They zip the code, upload it to Elastic Beanstalk, and within minutes the app is running with load balancing, auto-scaling, and health monitoring — without configuring any infrastructure.

## Quick memory hook
**"Beanstalk = Upload code, AWS handles the rest — PaaS, not serverless"**
