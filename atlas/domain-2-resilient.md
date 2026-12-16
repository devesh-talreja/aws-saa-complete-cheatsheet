# Domain 2 · Design Resilient Architectures (26%)

```mermaid
flowchart TD
U["Client"] --> A["Regional ALB"]
    A --> B["Application, AZ A"]
    A --> C["Application, AZ B"]
    B --> Q["SQS queue"]
    C --> Q
    B --> D["Regional Multi-AZ database"]
    C --> D
    D -. "If required, replicate for DR" .-> R["Recovery Region"]
```

| Design concern | What to compare |
| --- | --- |
| Scale and decouple | Use SQS to buffer work, SNS to fan out notifications, and EventBridge to route matching events. ([AWS 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html), [AWS 2](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html), [AWS 3](https://docs.aws.amazon.com/sns/latest/dg/sns-fifo-topics.html), [AWS 4](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)) |
| Survive an AZ failure | Distribute application capacity across AZs. An RDS Multi-AZ DB instance has an unreadable standby. An RDS Multi-AZ DB cluster has two readers. ([AWS 1](https://docs.aws.amazon.com/autoscaling/ec2/userguide/disaster-recovery-resiliency.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)) |
| Recover from a wider outage | Tie backup and restore, pilot light, warm standby or active/active to RTO and RPO. Cross-Region data options include S3 CRR, DynamoDB global tables and Aurora Global Database. ([AWS 1](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html), [AWS 2](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-what-is-isnot-replicated.html), [AWS 3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html), [AWS 4](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)) |
| Choose resilient storage | EBS volumes are zonal; Regional EFS uses multiple AZs; S3 redundancy depends on storage class. ([AWS 1](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), [AWS 2](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html), [AWS 3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)) |

[Atlas index](README.md)
