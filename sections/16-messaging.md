# **Messaging & Event-Driven Architecture**

Decoupling components is a core AWS architectural principle. These services are the glue between components.

| Service | Pattern | Key Traits | Exam Scenario |
| ----- | ----- | ----- | ----- |
| SQS | Pull queue | Standard delivers at least once; FIFO orders within each message group and deduplicates producer retries. Consumers should remain idempotent. | Buffering and worker pools. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html), [AWS 2](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html), [AWS 3](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)) |
| SNS | Push pub/sub | Standard topics fan out to protocols such as SQS, Lambda, HTTP and email. FIFO topics can archive and replay messages. | Notifications and fan-out. ([AWS 1](https://docs.aws.amazon.com/sns/latest/dg/sns-fifo-topics.html), [AWS 2](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-archiving-replay.html), [AWS 3](https://docs.aws.amazon.com/sns/latest/dg/sns-quotas.html)) |
| EventBridge | Event bus with matching rules | Routes events from AWS services, applications and partners. Archives can replay events. | Event routing and SaaS integration. ([AWS 1](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html), [AWS 2](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-archive.html)) |
| Kinesis Data Streams | Real-time streaming | 24 hours to 365 days of retention and replay. Records have sequence numbers within shards; concurrent/batched producers should account for retries and ordering. | Clickstream, telemetry and replay. ([AWS 1](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 2](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutRecords.html)) |
| Amazon Data Firehose (formerly Kinesis Data Firehose) | Managed streaming delivery | S3, Redshift, OpenSearch and other destinations. Buffering hints depend on destination and configuration. | Deliver and optionally transform streaming data. ([AWS 1](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html), [AWS 2](https://docs.aws.amazon.com/firehose/latest/APIReference/API_BufferingHints.html)) |
| Amazon Managed Service for Apache Flink | Managed stateful stream processing | Run Apache Flink applications or supported Flink SQL. Kinesis Data Analytics for SQL Applications was discontinued. | Real-time aggregation and processing. ([AWS 1](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html), [AWS 2](https://docs.aws.amazon.com/kinesisanalytics/latest/dev/)) |
| Amazon MSK | Managed Apache Kafka | Kafka-compatible managed brokers. Application delivery guarantees depend on producer, consumer and transaction configuration. | Existing Kafka workloads. ([AWS](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html)) |
| Amazon MQ | Managed ActiveMQ or RabbitMQ brokers | Select protocols supported by the broker engine, such as JMS-compatible ActiveMQ or RabbitMQ over AMQP. | Broker migrations. ([AWS](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/welcome.html)) |

## **SQS Deep Dive**

| Property | Standard SQS | FIFO SQS |
| ----- | ----- | ----- |
| Ordering | Best effort | FIFO within each message group ID; groups can be processed concurrently. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html), [AWS 2](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)) |
| Delivery | At least once | Producer deduplication suppresses retries within the deduplication window. A received message can be delivered again if it is not deleted before visibility expires. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html), [AWS 2](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)) |
| Throughput | High throughput with API quotas | Non-high-throughput mode: 300 API calls/s per action per partition, or up to 3,000 messages/s in ten-message batches. High-throughput mode has Region-specific quotas. ([AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)) |
| Deduplication | Not supported | 5-minute deduplication window (content or ID based) |
| Use case | High throughput, order doesn't matter | Order processing, financial transactions |
| Queue name | Up to 80 characters, using alphanumeric characters, hyphens or underscores | Ends in `.fifo`; the suffix counts toward the limit. ([AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_CreateQueue.html)) |

### **SQS Important Properties**

| Property | Default | Max | Purpose |
| ----- | ----- | ----- | ----- |
| Visibility Timeout | 30 seconds | 12 hours | Duration message is hidden after consumer receives it; if not deleted, becomes visible again |
| Message Retention | 4 days | 14 days | How long messages stay in queue |
| Message size | Default queue maximum: 1 MiB | 1 MiB native; supported Extended Clients store up to 2 GB in S3 | SQS holds a pointer for extended payloads. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_CreateQueue.html), [AWS 2](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)) |
| Long Polling | 0 (short poll) | 20 seconds | Wait for messages instead of returning empty; reduces API calls and cost |
| Dead-letter queue | Optional | Configured through a redrive policy | SQS moves a message once its receive count exceeds the configured `maxReceiveCount`. ([AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)) |
| Delay Queue | 0 seconds | 15 minutes | Delay delivery of new messages by N seconds; useful for dependent processes |

| 💡 TIP: Extend visibility if processing takes longer than expected. Set a redrive policy and keep consumers idempotent. ([AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)) |
| :---- |

## **SNS vs SQS vs EventBridge — When to Choose**

| If the scenario says... | Choose |
| ----- | ----- |
| "Fan-out to multiple services simultaneously" (e.g., order placed → notify inventory, billing, shipping) | SNS → multiple SQS queues (SNS-SQS fan-out pattern) |
| "Decouple producer from consumer; buffer traffic spikes" | SQS (with or without SNS in front) |
| "Route events from AWS or third-party apps with filter rules" | EventBridge event bus. ([AWS](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)) |
| "Real-time stream processing, replay events, multiple consumers" | Kinesis Data Streams |
| "Deliver streaming data to S3 or Redshift without managing consumers" | Amazon Data Firehose. ([AWS](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)) |
| "Migrate existing RabbitMQ/ActiveMQ to managed service" | Amazon MQ |
| "Kafka workload, need Kafka API compatibility" | MSK (Managed Streaming for Kafka) |

## 

## **Kinesis Shards & Scaling**

**Shard capacity:** Plan sustained writes at up to 1 MB/s or 1,000 records/s per shard, and shared polling reads at up to 2 MB/s per shard. Up to 10 MiB per record is supported for intermittent large records using burst capacity. Check the relevant provisioned or on-demand quotas. ([AWS](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html))

**Enhanced fan-out:** Each registered consumer gets dedicated read throughput up to 2 MB/s per shard. Registered consumer limits are 20 for provisioned and On-demand Standard streams and 50 for On-demand Advantage, shared with registered queues. ([AWS 1](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 2](https://docs.aws.amazon.com/streams/latest/dev/enhanced-consumers.html))

| 🧠 MNEMONIC: Data Streams ingests and retains data. Managed Service for Apache Flink processes streams. Data Firehose delivers data. ([AWS 1](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 2](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html), [AWS 3](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)) |
| :---- |

| NEXT: SECTION 8 — MONITORING, LOGGING, SECURITY & COMPLIANCE |
| :---: |

---

[< Elastic Load Balancing - Three Types Compared](15-load-balancing.md) | [Back to README](../README.md) | [Monitoring Stack - CloudWatch, CloudTrail, Config >](17-monitoring.md)
