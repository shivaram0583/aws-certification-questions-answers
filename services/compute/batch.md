# AWS Batch

## What it is
AWS Batch is a fully managed service that enables you to run batch computing workloads at any scale. It automatically provisions the optimal quantity and type of compute resources (EC2 or Fargate) based on the volume and requirements of the jobs you submit. You define the job, and Batch figures out where and how to run it.

## Category
Compute

## Core use case
Running large-scale batch processing jobs (data processing, simulations, analytics) without managing compute infrastructure.

## Key features
- **Job definitions** — specify the Docker container image, vCPUs, memory, and commands
- **Job queues** — submit jobs to queues with priority levels
- **Compute environments:**
  - **Managed** — Batch provisions and manages EC2/Fargate instances for you
  - **Unmanaged** — you manage the compute resources yourself
- **EC2 or Fargate** — run on EC2 instances (including Spot) or serverless Fargate
- **Spot Instance support** — significant cost savings (up to 90%) for fault-tolerant jobs
- **Array jobs** — run hundreds of parallel, independent jobs from a single submission
- **Job dependencies** — define job execution order (Job B waits for Job A)
- **Automatic scaling** — scales compute up and down based on job queue depth
- **Multi-node parallel jobs** — for tightly coupled HPC workloads
- **Integration** — works with Step Functions, EventBridge, CloudWatch

## Pricing model
- **AWS Batch itself is FREE**
- You pay only for the compute resources used (EC2 instances or Fargate)
- Use Spot Instances for significant savings on fault-tolerant workloads
- No upfront costs

## Security/compliance angle
- Jobs run in your VPC for network isolation
- IAM roles for job execution and resource access
- Secrets management through integration with Secrets Manager
- CloudTrail logging for API calls
- Encryption of data at rest and in transit

## Common exam traps
- **Batch ≠ Lambda** — Lambda is for *short-duration event-driven functions* (max 15 min); Batch is for *long-running batch jobs* (no time limit)
- **Batch is FREE** — you pay for the underlying compute (EC2/Fargate), not Batch itself
- **Batch uses Docker containers** — jobs are defined as container images
- Batch automatically provisions compute — you **don't** need to manage instances in managed environments
- **Spot Instances + Batch** = cost-effective for fault-tolerant batch workloads

## Compare with

| Service | Difference |
|---------|-----------|
| AWS Lambda | Lambda runs *short, event-driven functions* (15 min max); Batch runs *long-running batch jobs* with no time limit |
| Amazon EMR | EMR is for *Hadoop/Spark big data workloads*; Batch is for *general-purpose batch computing* |
| AWS Step Functions | Step Functions *orchestrates workflows*; Batch *executes batch computing jobs* |
| Amazon ECS | ECS runs *long-running containerized services*; Batch runs *batch jobs that start, process, and finish* |

## Example scenario
A pharmaceutical company needs to run 10,000 molecular simulations for drug discovery. They define a Batch job with the simulation Docker image, submit an array job of 10,000 tasks, and Batch automatically provisions Spot Instances to run them in parallel. The entire job completes in hours instead of weeks, at a fraction of the cost of On-Demand instances.

## Quick memory hook
**"AWS Batch = Job Factory"** — submit jobs, Batch handles the rest. Think: *"Long-running jobs, Docker containers, auto-scaled compute. Free service, pay for compute."*
