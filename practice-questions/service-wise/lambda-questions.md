# AWS Lambda — Practice Questions

---

## Q1. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to run a small piece of code that resizes images whenever they are uploaded to an Amazon S3 bucket. The code runs for about 30 seconds per image. They want zero server management and to pay only when the code executes. Which AWS service should they use?

A. Amazon EC2
B. AWS Elastic Beanstalk
C. AWS Lambda
D. Amazon ECS on Fargate

**Correct Answer:** C

**Explanation:** AWS Lambda is a serverless compute service that runs code in response to events (such as an S3 upload) without provisioning or managing servers. You pay only for the compute time consumed — measured in milliseconds. A 30-second execution fits within Lambda's limits. EC2 requires server management. Elastic Beanstalk is a platform service. ECS on Fargate is for containers, which is over-engineered for a simple function.

**Exam Tip:** Event-driven + short duration + no server management + pay per use = Lambda. Lambda is triggered by S3, API Gateway, DynamoDB Streams, SNS, SQS, CloudWatch Events, and many more.

---

## Q2. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company is debating whether to use AWS Lambda or Amazon EC2 for a new workload. The workload processes transactions continuously 24/7, with each transaction taking 20–25 minutes to complete. Which option is MOST appropriate and why?

A. AWS Lambda, because it is serverless and requires no management
B. Amazon EC2, because Lambda has a maximum execution timeout of 15 minutes
C. AWS Lambda, because it automatically scales to handle any number of transactions
D. Amazon EC2, because Lambda does not support transaction processing

**Correct Answer:** B

**Explanation:** AWS Lambda has a maximum execution timeout of 15 minutes (900 seconds). Since each transaction takes 20–25 minutes, Lambda cannot complete the processing. Amazon EC2 is appropriate for long-running, continuous workloads with no execution time limits. While Lambda does auto-scale and is serverless, the 15-minute timeout is a hard constraint that disqualifies it here.

**Exam Tip:** Lambda max timeout = 15 minutes. If processing exceeds 15 minutes, Lambda is NOT the answer — use EC2, ECS, or Fargate instead. This is a very commonly tested Lambda limitation.

---

## Q3. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

How is AWS Lambda pricing calculated?

A. By the number of EC2 instances allocated to run the function
B. By the number of requests and the duration of code execution (measured in milliseconds)
C. A flat monthly fee based on the amount of memory allocated
D. By the number of lines of code in the function

**Correct Answer:** B

**Explanation:** Lambda pricing is based on two factors: the number of requests (first 1 million per month are free) and the duration of execution measured in milliseconds, multiplied by the amount of memory allocated. You do not pay for idle time. There is no EC2 instance cost, no flat fee, and code size does not affect pricing.

**Exam Tip:** Lambda pricing = requests + duration (ms) × memory. Free tier = 1 million requests + 400,000 GB-seconds per month. No charge when code is not running.

---

## Q4. [Difficulty: Medium] [Domain: Cloud Technology and Services]

Which of the following is a valid event source that can trigger an AWS Lambda function?

A. An Amazon S3 object upload
B. A change in Amazon EC2 instance type
C. A manual reboot of an RDS database
D. A physical hardware failure in an AWS data center

**Correct Answer:** A

**Explanation:** Amazon S3 can trigger a Lambda function when objects are created, modified, or deleted in a bucket. Other common Lambda triggers include API Gateway, DynamoDB Streams, SQS, SNS, CloudWatch Events, Kinesis, and Cognito. EC2 instance type changes, manual RDS reboots, and hardware failures are not Lambda event sources.

**Exam Tip:** Common Lambda triggers: S3 events, API Gateway requests, DynamoDB Streams, SQS messages, SNS notifications, CloudWatch Events/EventBridge, Kinesis streams. Know the major event sources.

---

## Q5. [Difficulty: Tough] [Domain: Cloud Concepts]

A company is comparing AWS Lambda and Amazon EC2 for various workloads. Which of the following statements CORRECTLY describes a key difference between them?

A. Lambda supports any programming language; EC2 only supports Python and Java
B. Lambda requires you to manage the operating system; EC2 does not
C. Lambda automatically scales in response to incoming requests with no capacity planning; EC2 requires Auto Scaling configuration for similar behavior
D. Lambda is always cheaper than EC2 regardless of the workload pattern

**Correct Answer:** C

**Explanation:** Lambda scales automatically and instantly in response to each incoming event — there is no capacity planning or Auto Scaling setup. EC2 requires configuring Auto Scaling groups, launch templates, and scaling policies to achieve dynamic scaling. Lambda is not always cheaper — for 24/7 high-throughput workloads, EC2 with Reserved Instances can be more cost-effective. Both support multiple languages. EC2 requires OS management, not Lambda.

**Exam Tip:** Lambda = automatic scaling, no capacity planning, pay-per-invocation. EC2 = requires Auto Scaling config, pay for running time. Lambda is cheaper for sporadic/event-driven; EC2 is cheaper for steady-state 24/7 workloads.

---
