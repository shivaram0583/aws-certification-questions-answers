# AWS CloudFormation

## What it is
AWS CloudFormation is an Infrastructure as Code (IaC) service that lets you define and provision AWS resources using JSON or YAML templates. You describe what you want, and CloudFormation creates and configures it for you in the correct order. It treats your infrastructure like software — version-controlled, repeatable, and automated.

## Category
Management & Governance

## Core use case
Automating the creation and management of AWS infrastructure using code templates.

## Key features
- **Templates** — JSON or YAML files that describe your AWS resources
- **Stacks** — a collection of resources created from a single template
- **Change sets** — preview changes before applying them to a stack
- **Drift detection** — detect if resources were modified outside of CloudFormation
- **Nested stacks** — reuse common template patterns across stacks
- **Rollback** — automatically rolls back to previous state if creation/update fails
- **StackSets** — deploy stacks across multiple accounts and regions
- **Designer** — visual tool to create and modify templates

## Pricing model
- **CloudFormation itself is FREE**
- You only pay for the AWS resources it creates (EC2, RDS, S3, etc.)
- No additional charge for using the service

## Security/compliance angle
- Templates can be version-controlled in Git for audit trails
- Ensures consistent, repeatable deployments (reduces human error)
- IAM controls who can create/update/delete stacks
- Service roles allow CloudFormation to act with specific permissions
- Helps meet compliance by codifying approved architectures

## Common exam traps
- **CloudFormation is FREE** — you pay only for resources created, not for CloudFormation itself
- **CloudFormation ≠ Elastic Beanstalk** — CloudFormation provisions *any* AWS resource via templates; Elastic Beanstalk is specifically for *deploying applications*
- **CloudFormation ≠ OpsWorks** — OpsWorks uses Chef/Puppet for configuration management
- **Templates are declarative** — you describe *what* you want, not *how* to build it
- CloudFormation uses templates; Terraform is a third-party alternative (not an AWS service)

## Compare with

| Service | Difference |
|---------|-----------|
| Elastic Beanstalk | Beanstalk *deploys applications* with managed infrastructure; CloudFormation *provisions any AWS resource* via templates |
| CDK (Cloud Development Kit) | CDK lets you write infrastructure in programming languages (Python, TypeScript); it generates CloudFormation templates |
| Terraform | Terraform is a third-party IaC tool (multi-cloud); CloudFormation is AWS-native |
| Systems Manager | Systems Manager *manages existing resources*; CloudFormation *creates and provisions* resources |

## Example scenario
You need to deploy the same web application across dev, staging, and production environments. You write a CloudFormation template that defines an EC2 instance, RDS database, S3 bucket, and VPC. You deploy the same template three times with different parameter values for each environment, ensuring consistency.

## Quick memory hook
**"CloudFormation = Blueprint Builder"** — write a template, get infrastructure. Free service, pay for what it builds. Think: *"I describe it in YAML, AWS builds it."*
