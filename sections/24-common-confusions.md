# **Most-Confused Services & Concepts**

## **Global Accelerator vs CloudFront**

| Dimension | Global Accelerator | CloudFront |
| ----- | ----- | ----- |
| What it does | Routes TCP/UDP globally via AWS's network using endpoint health and configured traffic controls | CDN for HTTP/HTTPS content delivery and edge caching. ([AWS 1](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html), [AWS 2](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-health-check-options.html), [AWS 3](https://aws.amazon.com/cloudfront/features/)) |
| Caching? | NO — purely routing/load balancing | YES — main feature; caches static and dynamic content |
| Protocol | Any TCP/UDP (HTTP included but not specialized) | HTTP/HTTPS/WebSocket only |
| IP addresses | Standard accelerators include two static IPv4 addresses; dual-stack adds two IPv6 addresses | Default shared addresses are dynamic. Dedicated Anycast static IP lists are available for compatible distributions and allowlisting. ([AWS 1](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html), [AWS 2](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/request-static-ips.html)) |
| Best for | Gaming (UDP), IoT, VoIP, APIs without caching, failover for non-HTTP | Web apps, media delivery, static/dynamic web content |
| Health/failover | Health-based endpoint selection, with timing dependent on endpoint type and settings | Origin-group failover uses configured errors for GET, HEAD and OPTIONS, plus connection failure behavior. ([AWS 1](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-health-check-options.html), [AWS 2](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/high_availability_origin_failover.html)) |
| Exam keyword | "static IP", "non-HTTP", "gaming", "failover globally", "consistent performance" | "cache", "CDN", "reduce origin load", "static assets", "media streaming" |

## **SQS vs SNS vs Kinesis**

| Dimension | SQS | SNS | Kinesis |
| ----- | ----- | ----- | ----- |
| Pattern | Queue (pull) | Pub/Sub (push) | Stream (pull) |
| Ordering | Standard: best effort. FIFO: per message group. | Standard: best effort. FIFO: per message group for supported subscribers. | Ordered within shard. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html), [AWS 2](https://docs.aws.amazon.com/sns/latest/dg/sns-fifo-topics.html), [AWS 3](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html)) |
| Retention | 1 minute to 14 days | Standard pushes notifications. Eligible FIFO topics can archive messages. | 24 hours by default, extendable to 365 days. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html), [AWS 2](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-archiving-replay.html), [AWS 3](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html)) |
| Consumers | Competing consumers. FIFO supports parallelism across message groups. | Many subscribers, with topic/endpoint quotas. | Multiple readers; enhanced fan-out registration quotas apply. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html), [AWS 2](https://docs.aws.amazon.com/sns/latest/dg/sns-quotas.html), [AWS 3](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 4](https://docs.aws.amazon.com/streams/latest/dev/enhanced-consumers.html)) |
| Throughput | Standard/FIFO quotas and modes differ. | Service quotas vary by topic type, Region and API. | Provisioned and on-demand modes. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html), [AWS 2](https://docs.aws.amazon.com/sns/latest/dg/sns-quotas.html), [AWS 3](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html)) |
| Replay | Can redrive a supported DLQ | Configurable FIFO archive/replay | Consumers can re-read retained records. ([AWS 1](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html), [AWS 2](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-archiving-replay.html), [AWS 3](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html)) |
| Use case | Worker pools, decoupling, buffering | Notifications, fan-out | Real-time analytics, click stream, IoT |

## 

## 

## **EBS vs EFS vs S3**

| Dimension | EBS | EFS | S3 |
| ----- | ----- | ----- | ----- |
| Type | Block storage | File storage (NFS) | Object storage |
| Access | Attach to EC2 in the same AZ. Eligible io1/io2 volumes support Multi-Attach. | NFS mounts from supported clients. | Access with the S3 API/HTTPS or use supported Mountpoint operations. ([AWS 1](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html), [AWS 2](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html), [AWS 3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mountpoint.html)) |
| Scope | Single AZ | Regional or One Zone | Bucket resides in a selected Region. Storage class determines AZ redundancy. ([AWS 1](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), [AWS 2](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html), [AWS 3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)) |
| Scaling | Modify supported volumes or restore/copy as appropriate | Storage grows with use | Storage scales automatically, within service limits for individual objects and requests. ([AWS 1](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), [AWS 2](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html), [AWS 3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html)) |
| Performance | Up to 256,000 IOPS with supported io2 configurations | Elastic, Provisioned or Bursting throughput depending on configuration | High object request throughput; optimize with partitioned prefixes and parallel requests. ([AWS 1](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), [AWS 2](https://docs.aws.amazon.com/efs/latest/ug/performance.html), [AWS 3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)) |
| Use case | OS boot volumes, databases | Shared config files, CMS content, web serving | Backup, archives, static websites, data lake |
| Cost model | Per GB provisioned | Per GB stored (+ throughput mode option) | Per GB stored \+ requests \+ data transfer |

## **RDS Multi-AZ vs Aurora vs Aurora Global Database**

| Deployment | Layout | Read scaling and failover |
| ----- | ----- | ----- |
| RDS Multi-AZ DB instance | Primary and synchronous standby across two AZs | Standby does not serve reads. Failover is typically 60–120 seconds. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)) |
| RDS Multi-AZ DB cluster | Writer and two readable standby instances across three AZs | Can serve reads from the readers. Failover is typically under 35 seconds. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-failover.html)) |
| Aurora | Regional shared storage spans three AZs; up to 15 Aurora Replicas per cluster | With a replica, recovery is typically under 60 seconds and often under 30. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)) |
| Aurora Global Database | One primary and up to ten read-only secondary Regions | Asynchronous replication. Typical RPO is measured in seconds, with RTO on the order of minutes. Planned switchover can avoid data loss. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html)) |

## **CloudWatch vs CloudTrail vs Config vs Trusted Advisor**

| Service | Question it Answers | Data Source | Memory Aid |
| ----- | ----- | ----- | ----- |
| CloudWatch | How is my application PERFORMING? | Metrics, logs from AWS services and applications | Watch \= performance monitoring |
| CloudTrail | WHO called what AWS API, WHEN? | AWS API call logs (management \+ data events) | Trail \= footprints (audit trail) |
| AWS Config | Is recorded infrastructure compliant? | Configuration item history for supported, configured resource types and rule evaluations | Config = configuration compliance. ([AWS](https://docs.aws.amazon.com/config/latest/developerguide/resource-config-reference.html)) |
| Trusted Advisor | Am I following AWS BEST PRACTICES? | AWS analysis of your account | Advisor \= recommendations |

## **Cognito User Pools vs Identity Pools**

| Feature | User Pool | Identity Pool |
| ----- | ----- | ----- |
| Purpose | Handles user sign-up, sign-in, MFA, password reset | Exchanges tokens for temporary AWS credentials (STS) |
| Output | JWT ID and access tokens and a separate refresh token | AWS access key ID, secret access key and session token. ([AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)) |
| Who are the users? | App users | Supported identity providers and optionally unauthenticated guest identities. ([AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)) |
| AWS service access? | App/API authentication through tokens | IAM role credentials for permitted AWS API actions. ([AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)) |
| Exam scenario | "user login for web/mobile app" | "users need direct access to S3 from mobile app" |

## **Direct Connect vs VPN vs PrivateLink vs Peering**

| Option | What it is | Use when |
| ----- | ----- | ----- |
| Site-to-Site VPN | Encrypted IPsec tunnels | Standard tunnels support up to 1.25 Gbps each. Eligible large-bandwidth tunnels support up to 5 Gbps each. ([AWS](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)) |
| Direct Connect | Private dedicated or hosted connection | Dedicated ports include 1/10/100/400 Gbps depending on location. Use eligible MACsec or VPN for encryption where appropriate. ([AWS 1](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html), [AWS 2](https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html)) |
| VPC Peering | Direct VPC-to-VPC private link | Connect two VPCs (same or different account/region); non-transitive; no overlapping CIDR |
| Transit Gateway | Central hub connecting many VPCs \+ on-prem | Scale beyond peering mesh; transitive routing; simplify hub-and-spoke network |
| PrivateLink | Expose eligible services or resources without full VPC peering | Use appropriate endpoint types. Interface endpoints use endpoint ENIs and DNS. Gateway endpoints use route tables. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/privatelink/create-endpoint-service.html), [AWS 3](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-resources.html)) |
| VPC endpoints | Private access to supported services and VPC resources | S3 and DynamoDB support gateway and interface endpoints. Compare requirements for private DNS, on-premises reachability and costs. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html), [AWS 3](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)) |

| NEXT: SECTION 12 — PRACTICE QUESTIONS BY DOMAIN |
| :---: |

---

[< Other Important Services](23-other-services.md) | [Back to README](../README.md) | [Exam-Style Practice Questions >](25-practice-questions.md)
