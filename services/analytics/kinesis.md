# Amazon Kinesis

## What it is
Amazon Kinesis is a platform for real-time streaming data collection, processing, and analysis. It enables you to ingest and process massive amounts of data in real time — such as IoT sensor data, clickstreams, application logs, and social media feeds. Think of it as a real-time data pipeline.

## Category
Analytics

## Core use case
Collecting, processing, and analyzing real-time streaming data at scale.

## Key features
- **Kinesis Data Streams** — capture and store streaming data for custom processing
  - Consumers: Lambda, EC2, KCL applications
  - Data retained for 24 hours (up to 365 days)
  - Shards determine throughput
- **Kinesis Data Firehose** — easiest way to load streaming data into destinations
  - Delivers to S3, Redshift, OpenSearch, and third-party tools (Splunk, Datadog)
  - Near real-time (buffers before delivery)
  - Fully managed — no shards to manage
- **Kinesis Data Analytics** — analyze streaming data using SQL or Apache Flink
  - Real-time transformations, aggregations, and anomaly detection
- **Kinesis Video Streams** — capture, process, and store video streams
  - Security cameras, dashcams, media processing
- **Scalable** — handles gigabytes per second of data
- **Integrates with Lambda, S3, Redshift, EMR**

## Pricing model
- **Data Streams**: pay per shard-hour + PUT payload units
- **Firehose**: pay per GB of data ingested
- **Data Analytics**: pay per Kinesis Processing Unit (KPU) hour
- **Video Streams**: pay per GB of data ingested + stored
- No upfront costs

## Security/compliance angle
- Server-side encryption at rest (KMS)
- Encryption in transit (TLS)
- VPC endpoints for private connectivity
- IAM policies control access to streams
- Integrates with CloudTrail for API logging

## Common exam traps
- **Kinesis = REAL-TIME** — when the exam says "real-time data processing," think Kinesis
- **Kinesis ≠ SQS** — Kinesis is for *real-time streaming analytics*; SQS is for *message queuing between components*
- **Firehose ≠ Data Streams** — Firehose is *fully managed delivery*; Data Streams is *custom processing with shards*
- Firehose is **near real-time** (buffers data), not exactly real-time
- Data Streams uses **shards** — each shard has a read/write capacity limit

## Compare with

| Service | Difference |
|---------|-----------|
| Amazon SQS | SQS is a *message queue for decoupling*; Kinesis is for *real-time streaming analytics* |
| Amazon MSK (Managed Kafka) | MSK is *managed Apache Kafka*; Kinesis is *AWS-native streaming*. Similar use cases |
| AWS Glue | Glue is *batch ETL*; Kinesis handles *real-time data streams* |
| Amazon EventBridge | EventBridge routes *events between services*; Kinesis processes *high-volume data streams* |

## Example scenario
An e-commerce website needs to analyze user clickstream data in real time to detect trending products. They use Kinesis Data Streams to capture clicks, Kinesis Data Analytics to aggregate trends in real time, and Kinesis Data Firehose to deliver processed data to S3 and Redshift for long-term analysis.

## Quick memory hook
**"Kinesis = Real-Time Data River"** — data flows in, gets processed as it moves. Think: *"Real-time? Kinesis. Streams, Firehose, Analytics."*
