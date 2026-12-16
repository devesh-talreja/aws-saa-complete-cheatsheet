# Storage and databases

```mermaid
flowchart TD
A["Access pattern"] --> B["Object API"]
    A --> C["Block or file access"]
    A --> D["Query model"]
    B --> S["S3"]
    C --> E["EBS, EFS or FSx"]
    D --> R["RDS or Aurora"]
    D --> N["DynamoDB, DocumentDB or Neptune"]
    D --> W["Redshift or OpenSearch"]
```

- S3 storage class determines resilience and retrieval behavior. EBS provides zonal block storage, EFS offers shared NFS, and FSx provides workload-specific managed file systems. ([AWS 1](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html), [AWS 2](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), [AWS 3](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html), [AWS 4](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html))
- DynamoDB provides single-digit millisecond performance for supported access patterns; cache hits in DAX can provide microsecond latency. Instance Store is ephemeral block storage. ([AWS 1](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html), [AWS 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.concepts.html), [AWS 3](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html))
- Amazon MemoryDB is a durable in-memory database; ElastiCache is a cache with engine- and configuration-dependent features. QLDB is retired and Timestream for LiveAnalytics is closed to new customers. ([AWS 1](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb-for-redis.html), [AWS 2](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html), [AWS 3](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/backups.html), [AWS 4](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html), [AWS 5](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html))
- Use DataSync or Transfer Family for supported file/object movement, and DMS for supported database migrations. ([AWS 1](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html), [AWS 2](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html), [AWS 3](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html))

[Atlas index](../README.md)
