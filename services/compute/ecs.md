# Amazon ECS (Elastic Container Service)

## What it is
Amazon ECS is a fully managed container orchestration service that allows you to run and manage Docker containers on AWS. You can run containers on EC2 instances you manage, or use AWS Fargate for serverless container execution.

## Category
Compute (Containers)

## Core use case
When a company wants to run containerized applications using Docker with deep AWS integration for scheduling, scaling, and managing containers.

## Key features
- Deep integration with AWS services (IAM, VPC, ELB, CloudWatch)
- Two launch types: EC2 (you manage instances) and Fargate (serverless)
- Task definitions (blueprints for containers)
- Service auto-scaling
- Service discovery
- Integration with ECR (Elastic Container Registry) for private Docker images
- Support for Docker Compose

## Pricing model
- **ECS itself is free**
- EC2 launch type: pay for the EC2 instances
- Fargate launch type: pay per vCPU and memory per second

## Security/compliance angle
- Task-level IAM roles for fine-grained permissions
- Runs inside your VPC
- Secrets management via Secrets Manager or SSM Parameter Store
- Image scanning via Amazon ECR

## Common exam traps
- **ECS vs EKS:** ECS = AWS-native; EKS = standard Kubernetes
- **ECS vs Fargate:** ECS is the orchestrator; Fargate is a launch type (serverless compute)
- ECS with Fargate = no EC2 management; ECS with EC2 = you manage instances

## Compare with
| Service | Difference |
|---------|-----------|
| **EKS** | Managed Kubernetes (open source, portable); ECS is AWS-native |
| **Fargate** | Serverless compute FOR ECS/EKS, not a separate orchestrator |
| **Lambda** | Serverless functions, not containers |
| **Elastic Beanstalk** | PaaS for app deployment; supports Docker but less flexible |

## Example scenario
A microservices company runs 12 containerized services on ECS using Fargate. Each service has its own task definition, auto-scales independently, and communicates via Application Load Balancer path-based routing.

## Quick memory hook
**"ECS = AWS-native Docker orchestration — run on EC2 or Fargate"**
