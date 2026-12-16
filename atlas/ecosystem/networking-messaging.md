# Networking, delivery and integration

```mermaid
flowchart TD
C["Client"] --> D["Route 53 DNS"]
    C --> F["CloudFront or Global Accelerator"]
    F --> L["Regional ALB or NLB"]
    L --> A["Application targets"]
    A --> Q["SNS, SQS or EventBridge"]
    Q --> W["Workers or workflows"]
```

| Decision | Rule |
| --- | --- |
| DNS and global traffic | Use Route 53 policy per requirement. CloudFront is an HTTP CDN; Global Accelerator optimizes TCP or UDP routes over AWS's network. ([AWS 1](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html), [AWS 2](https://aws.amazon.com/cloudfront/features/), [AWS 3](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)) |
| Regional ingress and inspection | ALB routes HTTP at Layer 7; NLB can target an ALB with supported transport settings; GWLB inserts inspection appliances through GENEVE. NLB has no Lambda target type. ([AWS 1](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html), [AWS 2](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/application-load-balancer-target.html), [AWS 3](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-target-groups.html), [AWS 4](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/gateway-load-balancers.html)) |
| Async work and workflows | Use SQS for buffering, SNS to fan out, EventBridge for rule-based routing, or Step Functions for stateful orchestration. FIFO producer deduplication still requires idempotent consumer logic. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html), [AWS 2](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html), [AWS 3](https://docs.aws.amazon.com/sns/latest/dg/sns-fifo-topics.html), [AWS 4](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html), [AWS 5](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)) |
| Ingest, process, deliver | Kinesis Data Streams retains streaming data, Managed Service for Apache Flink processes it, and Amazon Data Firehose delivers it to destinations. ([AWS 1](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 2](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html), [AWS 3](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)) |

[Atlas index](../README.md)
