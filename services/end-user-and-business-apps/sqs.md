# Amazon SQS (Simple Queue Service)

## What it is
Amazon SQS is a fully managed message queue service that enables you to decouple and scale distributed application components. Producers send messages to a queue, and consumers poll (pull) messages from the queue for processing. It was the very first AWS service ever launched.

## Category
Application Integration / Messaging

## Core use case
Decoupling application components by placing a message queue between producers and consumers for reliable, asynchronous communication.

## Key features
- **Two queue types:**
  - **Standard Queue** — nearly unlimited throughput, at-least-once delivery, best-effort ordering
  - **FIFO Queue** — exactly-once processing, strict ordering, up to 300 messages/second (3,000 with batching)
- **Message retention** — 1 minute to **14 days** (default: 4 days)
- **Message size** — up to 256 KB per message
- **Visibility timeout** — prevents other consumers from processing a message while one consumer is working on it
- **Dead-letter queues (DLQ)** — capture messages that fail processing after max retries
- **Long polling** — reduces empty responses and costs (waits for messages instead of returning immediately)
- **Delay queues** — postpone delivery of new messages for a specified time
- **Server-side encryption** — SSE with KMS
- **Fully managed** — no infrastructure to manage, auto-scales

## Pricing model
- Pay per million requests
- **Free tier: 1 million requests per month** (forever, not just 12 months)
- Data transfer charges for cross-region
- No upfront costs

## Security/compliance angle
- Server-side encryption (SSE) with KMS
- IAM policies and queue policies control access
- VPC endpoints for private connectivity
- CloudTrail logging for API calls
- Dead-letter queues for monitoring and debugging failed messages

## Common exam traps
- **SQS = PULL (poll)** — consumers pull messages from the queue. NOT push.
- **SQS ≠ SNS** — SQS is a *queue (one consumer pulls)*; SNS is *pub/sub (pushes to many)*
- **Standard = at-least-once** — messages might be delivered more than once
- **FIFO = exactly-once** — messages are processed once, in order
- **14 days max retention** — after that, messages are deleted
- **SQS does NOT guarantee ordering in Standard queues** — use FIFO if order matters
- The exam loves the **SNS + SQS fan-out** pattern

## Compare with

| Service | Difference |
|---------|-----------|
| Amazon SNS | SNS *pushes to multiple subscribers* (pub/sub); SQS *queues messages for one consumer to pull* |
| Amazon Kinesis | Kinesis is for *real-time streaming analytics*; SQS is for *message queuing and decoupling* |
| Amazon EventBridge | EventBridge *routes events with rules*; SQS *queues messages between components* |
| Amazon MQ | MQ is for *migrating existing message brokers* (ActiveMQ, RabbitMQ); SQS is *cloud-native queuing* |

## Example scenario
Your web application receives image upload requests. Instead of processing images synchronously (which would slow down the user), the web server sends a message to an SQS queue with the image details. A separate fleet of worker instances polls the queue, downloads the image from S3, processes it (resize, thumbnail), and deletes the message from the queue. If a worker fails, the message becomes visible again for another worker to process.

## Quick memory hook
**"SQS = Post Office Mailbox"** — messages wait in the queue until a consumer picks them up. Think: *"Queue, poll, decouple. Standard or FIFO."*
