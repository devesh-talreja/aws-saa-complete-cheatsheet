# Frequently confused services · Part 1

```mermaid
flowchart TD
E["Event producer"] --> B["SNS fan-out or EventBridge rules"]
    B --> Q["SQS per consumer"]
    Q --> W["Workers"]
    E --> K["Kinesis Data Streams"]
    K --> R["Independent readers"]
```

| Comparison | Selection rule |
| --- | --- |
| CloudFront vs Global Accelerator | CDN and HTTP edge functions vs a static-IP network entry point for TCP/UDP. CloudFront has an optional dedicated static-IP feature. ([AWS 1](https://aws.amazon.com/cloudfront/features/), [AWS 2](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/request-static-ips.html), [AWS 3](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)) |
| SQS vs SNS vs EventBridge vs Kinesis | Pull queue for workers; push topic for fan-out; event bus for rules; retained, replayable stream for independent readers. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html), [AWS 2](https://docs.aws.amazon.com/sns/latest/dg/sns-fifo-topics.html), [AWS 3](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html), [AWS 4](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html)) |
| EBS vs EFS vs S3 | Zonal block storage, shared NFS, or objects accessed by API. ([AWS 1](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), [AWS 2](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html), [AWS 3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)) |
| Cognito pools | User pool issues application tokens. Identity pool exchanges supported identities for IAM credentials. ([AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)) |
| Multi-AZ vs multi-Region | Choose based on failure scope. Map regional and multi-Region designs to the workload's tested RTO and RPO. ([AWS 1](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_fault_isolation_multiaz_region_system.html), [AWS 2](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)) |

[Atlas index](../README.md)
