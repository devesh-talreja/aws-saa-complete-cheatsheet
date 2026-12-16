# **AWS Lambda**

Lambda runs code without provisioning servers. The table covers standard Lambda event functions and their integrations. ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html))

## **Lambda Key Facts for the Exam**

| Property | Limit / Detail |
| ----- | ----- |
| Max execution timeout | 15 minutes (900 seconds) |
| Max memory | 128 MB to 10,240 MB (10 GB); CPU scales proportionally with memory |
| Max deployment package | 50 MB compressed for direct API/SDK upload (use S3 for larger ZIPs), 250 MB uncompressed including layers, or 10 GB uncompressed for a container image. ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)) |
| Configurable `/tmp` storage | 512 MB to 10,240 MB. ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)) |
| Concurrent executions | Documented default of 1,000 per Region, adjustable. New accounts may start with lower quotas. ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)) |
| Reserved concurrency | Guarantees N executions for one function; reduces pool for others |
| Provisioned concurrency | Pre-initializes a configured number of environments for a function version or alias. Traffic above that allocation can use on-demand environments and incur cold starts. ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)) |
| Event sources (triggers) | S3, DynamoDB Streams, Kinesis, SQS, SNS, EventBridge, API Gateway, ALB, Cognito, etc. |
| Pricing | Standard on-demand charges are based on requests and GB-seconds, with applicable pricing by Region, architecture and tier. ([AWS](https://aws.amazon.com/lambda/pricing/)) |

## **Lambda vs EC2 — When to Choose Each**

| Choose Lambda When... | Choose EC2 When... |
| ----- | ----- |
| Event-driven, sporadic traffic | Continuously running processes |
| Tasks under 15 minutes | Long-running jobs (\> 15 min) |
| No server management desired | Full OS control needed |
| Variable/unpredictable load | Predictable steady-state load (Reserved Instances save money) |
| Simple stateless functions | Stateful applications with local storage needs |

## **Lambda Destinations & Error Handling**

**Asynchronous Lambda:** For function errors, Lambda retries twice by default. Throttling and system errors are retried with backoff subject to the event age limit. Destinations can capture invocation records for success or failure. An asynchronous DLQ keeps the original failed event. ([AWS 1](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html), [AWS 2](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html))

| 💡 TIP: For SQS event-source mappings, the default batch size is 10. Standard queues allow up to 10,000 configured messages per batch, subject to the payload limit. FIFO is limited to 10 in default polling mode and supports up to 10,000 in provisioned polling mode. Messages reappear after the visibility timeout on failure unless deleted. Configure a redrive policy and use partial batch responses to retry only failed messages. ([AWS 1](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html), [AWS 2](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-10K-batch-size-SQSFIFO/)) |
| :---- |

---

[< EC2 - Elastic Compute Cloud](02-ec2.md) | [Back to README](../README.md) | [Containers on AWS: ECS, EKS, Fargate >](04-containers.md)
