# Domain 3 · Design High-Performing Architectures (24%)

```mermaid
flowchart TD
A["Observed bottleneck"] --> B["Compute"]
    A --> C["Storage and database"]
    A --> D["Network"]
    A --> E["Ingestion"]
    B --> F["CPU, memory, concurrency"]
    C --> G["IOPS, read scaling, cache hits"]
    D --> H["Latency, traffic path, link capacity"]
    E --> I["Record size, throughput, replay"]
```

- Match EC2 instance families to compute, memory and I/O needs. Use Lambda for supported event-driven workloads, or ECS/EKS with the appropriate compute option for containers. ([AWS 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html), [AWS 2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html), [AWS 3](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html), [AWS 4](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html), [AWS 5](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html))
- Compare EBS IOPS and throughput, EFS throughput mode, Aurora/RDS replicas, DynamoDB key distribution and ElastiCache caching patterns. ([AWS 1](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), [AWS 2](https://docs.aws.amazon.com/efs/latest/ug/performance.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html), [AWS 4](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html), [AWS 5](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html), [AWS 6](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html))
- CloudFront optimizes content delivery; Global Accelerator supplies a network entry point with static Anycast IPs; Direct Connect supplies private connectivity. ([AWS 1](https://aws.amazon.com/cloudfront/features/), [AWS 2](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html), [AWS 3](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html))
- Use CloudWatch metrics and distributed traces to identify the constraining component. Compare Kinesis streams, Flink processing and Firehose delivery when analyzing ingestion. ([AWS 1](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html), [AWS 2](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html), [AWS 3](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 4](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html), [AWS 5](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html))

[Atlas index](README.md)
