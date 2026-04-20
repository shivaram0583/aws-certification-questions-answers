# AWS Fargate

## What it is
AWS Fargate is a serverless compute engine for containers that works with both Amazon ECS and Amazon EKS. Fargate removes the need to provision and manage the underlying EC2 instances — you just define your container requirements (CPU, memory), and Fargate handles the rest.

## Category
Compute (Serverless Containers)

## Core use case
When a company wants to run containers without managing, patching, or scaling the underlying servers.

## Key features
- Serverless — no EC2 instance management
- Define CPU and memory per task/pod
- Automatic scaling
- Pay per vCPU and memory used per second
- Integrates with ECS and EKS
- Each task runs in its own isolated environment
- Built-in security isolation (task-level)

## Pricing model
- Pay per vCPU and per GB of memory per second
- No charges for ECS/EKS — only for Fargate compute
- Billed from image pull to task termination
- Fargate Spot available for fault-tolerant workloads (up to 70% discount)

## Security/compliance angle
- Each task has its own isolation boundary (no shared kernel)
- Task-level IAM roles
- Runs inside your VPC
- No SSH access to underlying infrastructure

## Common exam traps
- **Fargate is NOT a container orchestrator** — it's a compute engine used BY ECS/EKS
- **Fargate vs Lambda:** Fargate = containers; Lambda = functions
- Fargate eliminates EC2 management but costs more per unit than self-managed EC2

## Compare with
| Service | Difference |
|---------|-----------|
| **ECS on EC2** | You manage the EC2 instances |
| **Lambda** | Serverless functions (15 min max); Fargate = serverless containers (no time limit) |
| **EC2** | Full server control; Fargate = no server management |

## Example scenario
A startup runs their microservices on ECS with Fargate. They don't want to manage EC2 instances or worry about patching. Each microservice has its own task definition with specified CPU and memory, and Fargate handles provisioning.

## Quick memory hook
**"Fargate = Serverless containers — no EC2 to manage, works with ECS and EKS"**
