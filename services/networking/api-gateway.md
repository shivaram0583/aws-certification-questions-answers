# Amazon API Gateway

## What it is
Amazon API Gateway is a fully managed, serverless service that allows you to create, publish, maintain, monitor, and secure APIs at any scale. It acts as a "front door" for applications to access backend services such as Lambda functions, EC2 instances, or any HTTP endpoint. It supports RESTful APIs, HTTP APIs, and WebSocket APIs.

## Category
Networking & Content Delivery / Application Integration

## Core use case
Creating and managing APIs that serve as the entry point for serverless applications, typically paired with AWS Lambda to build fully serverless backends.

## Key features
- **Fully managed and serverless** — No infrastructure to manage, scales automatically
- **API types:**
  - **REST API** — Full-featured, supports API keys, throttling, caching, request/response transformation
  - **HTTP API** — Simpler, lower cost, lower latency (good for Lambda proxy and HTTP proxy)
  - **WebSocket API** — Real-time two-way communication (chat apps, streaming dashboards)
- **Integration with AWS Lambda** — Most common pattern for serverless architectures
- **Throttling and rate limiting** — Protect backend services from traffic spikes
- **API versioning and stages** — Deploy to dev, staging, prod environments
- **Caching** — Reduce backend calls by caching API responses
- **Request/response transformation** — Modify requests before forwarding and responses before returning
- **API keys and usage plans** — Control and meter access to APIs by third-party developers
- **Authorization options** — IAM, Lambda authorizers, Cognito User Pools
- **Monitoring** — Integrated with CloudWatch for metrics and logging

## Pricing model
- **Pay per API call** — Charged per million API requests received
- **Data transfer out** charges apply
- **Caching** charges based on cache size (optional)
- HTTP APIs are **cheaper** than REST APIs
- No minimum fees, no upfront commitments
- Free tier: 1 million REST API calls per month for 12 months

## Security/compliance angle
- Supports **HTTPS only** — All API endpoints are HTTPS (no unencrypted HTTP)
- **Authorization:** IAM policies, Lambda authorizers, Amazon Cognito
- **API keys** for access control and usage tracking
- **Throttling** to prevent abuse and DDoS
- AWS WAF integration for additional web application firewall protection
- Resource policies to control access from specific VPCs or IP ranges
- **Mutual TLS (mTLS)** support for client certificate authentication

## Common exam traps
- API Gateway is **serverless** — no servers to manage
- API Gateway + Lambda = **fully serverless architecture** — this is a very common exam pattern
- API Gateway is **not** just for Lambda — it can proxy to EC2, HTTP endpoints, and other AWS services
- **REST API vs HTTP API** — REST API has more features (caching, WAF, API keys); HTTP API is cheaper and simpler
- API Gateway provides **HTTPS endpoints only** — never HTTP
- Don't confuse API Gateway with **ELB** — API Gateway manages APIs (request/response), ELB distributes raw traffic to targets
- **WebSocket APIs** are for real-time bidirectional communication — different from REST

## Compare with

| Service | Difference |
|---------|------------|
| ELB (ALB) | ALB distributes HTTP traffic to targets; API Gateway manages API lifecycle with features like throttling, caching, and transformation |
| AppSync | AppSync is for GraphQL APIs; API Gateway is for REST, HTTP, and WebSocket APIs |
| Lambda | Lambda runs the code; API Gateway is the front door that triggers Lambda via HTTP requests |
| CloudFront | CloudFront is a CDN for caching content at edge locations; API Gateway manages API requests and routing |

## Example scenario
A company wants to build a mobile app backend without managing servers. The backend needs to handle user authentication, process requests, and store data in DynamoDB. **Solution:** Use Amazon API Gateway to expose REST APIs, AWS Lambda to process the business logic, Amazon Cognito for user authentication, and DynamoDB for storage — a fully serverless architecture with no infrastructure to manage.

## Quick memory hook
**API Gateway = Front Door for APIs** — The bouncer that lets API requests in, checks credentials, and sends them to the right backend (usually Lambda). Remember: **API Gateway + Lambda = Serverless.** Pay per call. HTTPS only. If the exam mentions "create APIs" or "serverless API" → API Gateway.
