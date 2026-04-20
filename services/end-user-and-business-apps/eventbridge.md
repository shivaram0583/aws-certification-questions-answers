# Amazon EventBridge

## What it is
Amazon EventBridge is a serverless event bus service that makes it easy to connect applications using events. It routes events from various sources to AWS services using rules. Think of it as an event router that listens for things happening and takes action automatically. It is the evolution of (and replaces) Amazon CloudWatch Events.

## Category
Application Integration

## Core use case
Building event-driven architectures by routing events between AWS services, SaaS apps, and custom applications using rules.

## Key features
- **Event bus** — receives events and routes them based on rules
  - **Default event bus** — receives events from AWS services
  - **Custom event buses** — for your own applications
  - **Partner event buses** — receive events from SaaS partners (Zendesk, Datadog, Auth0, etc.)
- **Rules** — match incoming events and route them to targets
  - **Event pattern rules** — filter by event content (source, detail-type, etc.)
  - **Schedule rules** — trigger on a cron or rate schedule
- **20+ AWS targets** — Lambda, SQS, SNS, Step Functions, Kinesis, API Gateway, ECS, and more
- **Schema registry** — discover and store event schemas automatically
- **Archive and replay** — store events and replay them later for debugging or reprocessing
- **Pipes** — point-to-point integrations with optional filtering and transformation
- **Serverless** — no infrastructure to manage

## Pricing model
- Pay per event published to the event bus
- Free tier: all AWS service events on the default event bus are free
- Custom and partner events: $1 per million events
- Archive: pay for storage
- Pipes: pay per event processed

## Security/compliance angle
- IAM policies control who can put/match events
- Resource-based policies for cross-account event sharing
- Encryption in transit
- CloudTrail logs all API activity
- Schema registry helps validate event formats

## Common exam traps
- **EventBridge = CloudWatch Events (evolved)** — the exam may reference either name
- **EventBridge ≠ SNS** — EventBridge *routes events with rules and filtering*; SNS *broadcasts to all subscribers*
- **EventBridge ≠ SQS** — EventBridge is an *event router*; SQS is a *message queue*
- AWS service events on the **default bus are free**
- EventBridge supports **scheduled rules** (like cron jobs) — the exam may ask about scheduled automation

## Compare with

| Service | Difference |
|---------|-----------|
| Amazon SNS | SNS *broadcasts to all subscribers*; EventBridge *routes events based on rules and content* |
| Amazon SQS | SQS is a *message queue for decoupling*; EventBridge is an *event router with pattern matching* |
| CloudWatch Events | EventBridge *replaces CloudWatch Events* with more features (partner buses, schema registry) |
| AWS Step Functions | Step Functions *orchestrates workflows*; EventBridge *routes events to trigger actions* |

## Example scenario
When an EC2 instance changes state (e.g., running → stopped), AWS automatically publishes an event to the default EventBridge bus. You create a rule that matches "EC2 Instance State-change Notification" events where the state is "terminated." The rule targets an SNS topic that emails your operations team. You also set up a scheduled rule to trigger a Lambda function every day at midnight for daily cleanup tasks.

## Quick memory hook
**"EventBridge = Smart Event Router"** — events come in, rules decide where they go. Think: *"If THIS happens, do THAT. Replaces CloudWatch Events."*
