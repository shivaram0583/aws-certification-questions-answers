# Amazon CloudWatch

## What it is
Amazon CloudWatch is a monitoring and observability service that provides data and actionable insights to monitor applications, respond to system-wide performance changes, and optimize resource utilization. It collects metrics, logs, and events from AWS resources and applications.

## Category
Monitoring

## Core use case
When a company needs to monitor AWS resources (EC2 CPU usage, RDS connections, Lambda invocations), set alarms, visualize metrics on dashboards, collect and analyze logs, or trigger automated actions based on thresholds.

## Key features
- **Metrics:** Collect and track built-in and custom metrics from AWS services
- **Alarms:** Set thresholds and trigger actions (Auto Scaling, SNS notifications)
- **Logs:** Collect, monitor, and store logs from EC2, Lambda, CloudTrail, etc.
- **Dashboards:** Create visualizations of metrics and logs
- **Events / EventBridge:** Respond to state changes in AWS resources
- **Anomaly Detection:** ML-based detection of unusual metric patterns
- **Contributor Insights:** Identify top contributors to system performance
- **Synthetics:** Canary scripts to monitor endpoints and APIs
- Basic monitoring: 5-minute intervals (free for EC2)
- Detailed monitoring: 1-minute intervals (paid for EC2)
- Log Insights for querying log data with a purpose-built query language

## Pricing model
- **Basic monitoring** is free (5-minute intervals for most services)
- Pay for custom metrics, detailed monitoring, dashboards, alarms, log ingestion/storage, and API calls
- **Free Tier:** 10 custom metrics, 10 alarms, 1 million API requests, 5 GB log data (always free portion)
- CloudWatch Logs: charged per GB ingested and stored

## Security/compliance angle
- Logs can include sensitive data — control access with IAM policies
- Cross-account monitoring possible via IAM roles
- Alarms can trigger security responses (stop instances, notify via SNS)
- Billing alarms can be set to monitor unexpected cost spikes
- CloudWatch is used with CloudTrail for comprehensive security monitoring

## Common exam traps
- **CloudWatch ≠ CloudTrail** — Watch = performance metrics/logs; Trail = API call audit logs
- **CloudWatch ≠ Config** — Watch = real-time metrics; Config = resource configuration history/compliance
- **CloudWatch Alarms can trigger Auto Scaling** — this is how auto-scaling knows when to scale
- **CloudWatch does NOT track who made API calls** — that's CloudTrail
- **Billing alarms** are set through CloudWatch (or AWS Budgets)
- Basic monitoring (5 min) is free; detailed (1 min) costs extra

## Compare with
| Service | Difference |
|---------|-----------|
| **CloudTrail** | Audit log of API calls (who did what), not performance metrics |
| **AWS Config** | Tracks resource configuration changes and compliance, not real-time metrics |
| **X-Ray** | Distributed tracing for debugging applications, not general monitoring |
| **Trusted Advisor** | Best practice recommendations, not real-time monitoring |

## Example scenario
A company sets a CloudWatch alarm on EC2 CPU utilization. When CPU exceeds 80% for 5 minutes, the alarm triggers an Auto Scaling policy to add more instances. When CPU drops below 30%, another alarm triggers scale-in. A separate billing alarm notifies the finance team if monthly spending exceeds $10,000.

## Quick memory hook
**"CloudWatch = WATCH your metrics, logs, and alarms — monitoring performance, not auditing actions"**
