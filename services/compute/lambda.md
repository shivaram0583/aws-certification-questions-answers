# AWS Lambda

## What it is
AWS Lambda is a serverless compute service that runs your code in response to events without provisioning or managing servers. You upload your code, define triggers, and Lambda handles everything else — scaling, patching, and high availability. You pay only for the compute time consumed.

## Category
Compute (Serverless)

## Core use case
When a company wants to run backend code in response to events (API calls, file uploads, database changes, scheduled tasks) without managing any servers.

## Key features
- Supports Python, Node.js, Java, Go, C#, Ruby, and custom runtimes
- Automatic scaling — runs code in parallel for each trigger
- Pay per request and per millisecond of compute time
- Integrates with 200+ AWS services and SaaS applications
- Event-driven: triggered by S3, API Gateway, DynamoDB, SNS, SQS, CloudWatch Events, etc.
- Maximum execution timeout: 15 minutes per invocation
- Supports up to 10 GB memory per function
- Built-in fault tolerance across multiple AZs
- Versions and aliases for deployment management

## Pricing model
- **Free Tier:** 1 million requests + 400,000 GB-seconds per month (always free)
- Pay per request: $0.20 per 1 million requests
- Pay per duration: based on memory allocated and execution time (GB-seconds)
- No charge when code is not running

## Security/compliance angle
- Runs inside AWS-managed infrastructure — AWS handles OS patching and server maintenance
- IAM execution roles define what AWS resources the function can access
- Supports VPC integration for accessing private resources
- Environment variables can be encrypted with KMS
- In the shared responsibility model, **AWS manages** the compute fleet, OS, runtime patching
- **Customer manages** the function code, IAM permissions, and data

## Common exam traps
- **Lambda is NOT for long-running processes** — max 15-minute timeout
- **Lambda vs EC2:** Lambda = no server management, event-driven, short tasks; EC2 = full server control, long-running
- **Lambda is serverless** — you never see or manage the underlying server
- Don't confuse Lambda's execution role (what it can access) with the trigger (what invokes it)
- Lambda is per-Region, but you can deploy it at edge with Lambda@Edge (via CloudFront)

## Compare with
| Service | Difference |
|---------|-----------|
| **EC2** | Full server control, long-running, you manage OS and patching |
| **Fargate** | Serverless containers (longer-running tasks, Docker-based) |
| **Elastic Beanstalk** | PaaS for full applications, not individual functions |
| **Step Functions** | Orchestrates multiple Lambda functions into workflows |

## Example scenario
An e-commerce company uses Lambda to automatically generate thumbnails whenever a customer uploads a product image to S3. The Lambda function triggers on the S3 PutObject event, processes the image, and saves the thumbnail back to another S3 bucket — all without any server management.

## Quick memory hook
**"Lambda = Run code without servers, pay only when it runs, max 15 minutes"**
