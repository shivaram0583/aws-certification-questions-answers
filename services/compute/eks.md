# Amazon EKS (Elastic Kubernetes Service)

## What it is
Amazon EKS is a managed Kubernetes service that makes it easy to run Kubernetes on AWS. EKS manages the Kubernetes control plane for you, handling availability, patching, and scaling. You can run pods on EC2 instances or on Fargate.

## Category
Compute (Containers)

## Core use case
When a company already uses Kubernetes or wants portable container orchestration that runs identically on AWS, on-premises, or other clouds.

## Key features
- Managed Kubernetes control plane (multi-AZ)
- Compatible with standard Kubernetes tooling (kubectl, Helm, etc.)
- EC2 and Fargate launch types
- Integration with AWS services (IAM, VPC, ELB, CloudWatch)
- EKS Anywhere for on-premises Kubernetes
- EKS Distro for self-managed Kubernetes

## Pricing model
- EKS control plane: $0.10 per hour per cluster
- Worker nodes: EC2 pricing or Fargate pricing
- EKS on Fargate: per vCPU + memory per second

## Security/compliance angle
- Kubernetes RBAC integrated with IAM
- Pods run in VPC with security groups
- Secrets management via Kubernetes secrets or AWS Secrets Manager

## Common exam traps
- **EKS vs ECS:** EKS = Kubernetes (portable, open source); ECS = AWS-native (simpler, deeper AWS integration)
- EKS is NOT free — there's a per-cluster per-hour charge
- EKS is for organizations committed to Kubernetes

## Compare with
| Service | Difference |
|---------|-----------|
| **ECS** | AWS-native container orchestration; simpler, no Kubernetes overhead |
| **Fargate** | Serverless compute for pods (used with EKS or ECS) |
| **Elastic Beanstalk** | PaaS for app deployment; less orchestration control |

## Example scenario
A company migrating from on-premises Kubernetes to AWS chooses EKS because their existing manifests, Helm charts, and CI/CD pipelines work without modification.

## Quick memory hook
**"EKS = Managed Kubernetes on AWS — portable, open source, standard tooling"**
