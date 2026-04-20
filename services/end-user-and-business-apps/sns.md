# Amazon SNS (Simple Notification Service)

## What it is
Amazon SNS is a fully managed pub/sub (publish/subscribe) messaging service that sends messages to multiple subscribers simultaneously. A publisher sends a message to a topic, and all subscribers to that topic receive the message instantly. It supports push-based delivery to email, SMS, HTTP endpoints, Lambda, SQS, and mobile devices.

## Category
Application Integration / Messaging

## Core use case
Sending notifications or messages to multiple subscribers at once using a pub/sub pattern (fan-out).

## Key features
- **Pub/sub model** — publishers send to topics, subscribers receive from topics
- **Multiple subscriber types:**
  - Email / Email-JSON
  - SMS text messages
  - HTTP/HTTPS endpoints
  - AWS Lambda functions
  - Amazon SQS queues
  - Mobile push notifications (iOS, Android, Fire OS)
- **Fan-out pattern** — one message to a topic reaches ALL subscribers
- **SNS + SQS fan-out** — publish to SNS, fan out to multiple SQS queues
- **FIFO topics** — ordered, exactly-once delivery (pairs with SQS FIFO queues)
- **Message filtering** — subscribers receive only messages matching their filter policy
- **Message encryption** — SSE using KMS
- **Dead-letter queues** — for failed deliveries
- **Millions of subscribers per topic**

## Pricing model
- Pay per publish, per delivery, and per API request
- Free tier: 1 million publishes + 100K HTTP/S deliveries + 1,000 email deliveries per month
- SMS pricing varies by country
- No upfront costs

## Security/compliance angle
- Server-side encryption (SSE) with KMS
- IAM and resource policies control who can publish/subscribe
- VPC endpoints for private connectivity
- Message encryption in transit (HTTPS)
- CloudTrail logging for API calls

## Common exam traps
- **SNS = PUSH** — messages are pushed TO subscribers. No polling.
- **SNS ≠ SQS** — SNS *pushes to multiple subscribers*; SQS is a *queue where consumers poll for messages*
- **SNS + SQS fan-out** — this is a classic exam pattern: SNS sends to multiple SQS queues for parallel processing
- SNS messages are **not persisted** — if no subscriber is available, the message can be lost (use DLQ or SQS)
- FIFO topics support **ordering and deduplication**

## Compare with

| Service | Difference |
|---------|-----------|
| Amazon SQS | SQS is a *message queue (pull/poll)*; SNS is *pub/sub (push to many)* |
| Amazon EventBridge | EventBridge *routes events with rules*; SNS *broadcasts to all subscribers of a topic* |
| Amazon SES | SES sends *emails at scale*; SNS sends *notifications across multiple channels* |
| Amazon Pinpoint | Pinpoint is for *marketing campaigns*; SNS is for *application-level notifications* |

## Example scenario
An e-commerce application uses SNS to notify multiple systems when an order is placed. The "OrderPlaced" topic fans out to: an SQS queue for order processing, a Lambda function to update inventory, and an email notification to the customer. One publish, three subscribers — all receive the message simultaneously.

## Quick memory hook
**"SNS = Megaphone"** — shout once, everyone hears it. Think: *"Pub/sub, push, fan-out. One to many."*
