# **Summary: Service Selection by Problem Type**

## **I need to store...**

| If you need to store... | Use this service |
| ----- | ----- |
| Files/objects up to 48.8 TiB each | S3; choose a storage class with the required AZ redundancy. ([AWS 1](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html), [AWS 2](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)) |
| Persistent block storage for EC2 | EBS; supported io1/io2 deployments offer same-AZ Multi-Attach. ([AWS 1](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), [AWS 2](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html)) |
| Shared filesystem across many Linux EC2 instances | EFS |
| Shared filesystem for Windows workloads with Active Directory | FSx for Windows File Server |
| Ultra-high IOPS for HPC or ML workloads | FSx for Lustre |
| Relational data with SQL queries | RDS. Supported engines include MySQL, PostgreSQL, MariaDB, Oracle, SQL Server and Db2. ([AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)) |
| Relational data needing high performance \+ auto-scaling | Aurora |
| Relational data with unknown/variable load (serverless SQL) | Aurora Serverless v2 |
| Non-relational key-value at any scale | DynamoDB |
| In-memory caching for microsecond reads (DynamoDB) | DAX |
| General-purpose in-memory cache with rich structures | ElastiCache for Valkey or Redis OSS. ([AWS](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html)) |
| Simple stateless distributed cache | ElastiCache for Memcached |
| Time-series data (IoT, metrics) | Timestream for InfluxDB is available. Timestream for LiveAnalytics is closed to new customers. ([AWS](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html)) |
| Graph data (social networks, fraud) | Neptune |
| Document data (MongoDB workloads) | DocumentDB |
| Data warehouse for OLAP analytics | Redshift |
| Ledger with cryptographic audit trail | Amazon QLDB is retired. Use an architecture that implements the required audit and verifiability guarantees. ([AWS](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html)) |
| Search index with full-text search | OpenSearch Service |
| Secrets / credentials with auto-rotation | Secrets Manager |
| Configuration values and encrypted parameters | Systems Manager Parameter Store supports `SecureString`. Use Secrets Manager if automatic rotation is required. ([AWS 1](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html), [AWS 2](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)) |

## 

## **I need to compute...**

| If you need to compute... | Use this service |
| ----- | ----- |
| Virtual machines with full OS control | EC2 |
| Run code without managing servers (standard event invocation up to 15 minutes) | Lambda. ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)) |
| Run containers without managing the underlying hosts | ECS on Fargate or eligible EKS workloads on Fargate. ([AWS 1](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html), [AWS 2](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html)) |
| Run Docker containers with Kubernetes (managed K8s) | EKS |
| Deploy code without managing servers/containers (PaaS) | Elastic Beanstalk |
| Batch processing at scale (HPC, ML training) | AWS Batch. ([AWS](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html)) |
| HPC with parallel/distributed computing | EC2 (HPC cluster placement group) \+ FSx for Lustre \+ EFA |
| Run code at CDN edge locations (lightweight) | CloudFront Functions |
| Run supported edge logic with more capabilities | Lambda@Edge, with quotas specific to viewer and origin events. ([AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html)) |
| Scientific computing, genomics, financial risk modeling | AWS Batch or EC2; choose CPU, memory or accelerator families according to workload. ([AWS 1](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html), [AWS 2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html)) |

## **I need to connect / network...**

| If you need to... | Use this service |
| ----- | ----- |
| Isolate workloads in a private network | VPC (with private subnets) |
| Give private subnet workloads outbound internet access | Public zonal or regional NAT gateway, as appropriate. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)) |
| Connect two VPCs directly (same or different accounts) | VPC Peering |
| Connect many VPCs in a hub-and-spoke model | Transit Gateway |
| Connect on-premises to AWS over internet (encrypted) | Site-to-Site VPN |
| Connect on-premises to AWS with dedicated line | Direct Connect |
| Expose a service to other accounts without full VPC peering | PrivateLink |
| Access S3 or DynamoDB privately from within a VPC at no endpoint charge | VPC gateway endpoint. Interface endpoints are also available for other reachability scenarios. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html)) |
| Access other AWS services from VPC without internet | VPC Interface Endpoint (PrivateLink) |
| Speed up global users to your application | CloudFront or Global Accelerator |
| Route DNS with health checks and traffic policies | Route 53 |
| Distribute HTTP/HTTPS traffic across EC2/containers/Lambda | ALB (Layer 7\) |
| Distribute TCP/UDP traffic with static IPs | NLB (Layer 4\) |
| Inspect traffic through appliances | Gateway Load Balancer (Layer 3), using GENEVE to connect the appliances. ([AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/gateway-load-balancers.html)) |

## **I need to secure / comply...**

| If you need to... | Use this service |
| ----- | ----- |
| Control who can do what in AWS | IAM (Users, Roles, Policies) |
| Authenticate users for your application | Cognito User Pools |
| Give app users temporary AWS credentials | Cognito Identity Pools |
| Detect threats and anomalous behavior | GuardDuty |
| Find vulnerabilities in EC2/containers/Lambda | Inspector |
| Discover PII in S3 | Macie |
| Protect web apps from attacks (XSS, SQLi) | WAF |
| Protect from DDoS attacks | Shield (Standard free; Advanced paid) |
| Centrally enforce policies across accounts | Firewall Manager |
| Aggregate security posture findings | Security Hub CSPM. ([AWS](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)) |
| Audit API calls (who did what, when) | CloudTrail |
| Track resource configuration changes \+ compliance | Config |
| Encrypt data with managed keys | KMS |
| Use dedicated hardware to protect key material | CloudHSM; verify the FIPS standard and cluster mode for the HSM type. ([AWS](https://docs.aws.amazon.com/cloudhsm/latest/userguide/hsm-types.html)) |
| Manage organization-wide account hierarchy | AWS Organizations \+ SCPs |
| Set up a multi-account landing zone with governance controls | AWS Control Tower. ([AWS](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)) |

## 

## 

## 

## **Key Numbers to Memorize**

| Fact | Number |
| ----- | ----- |
| S3 object max size | 48.8 TiB via multipart upload. AWS commonly describes this as 50 TB. ([AWS 1](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html), [AWS 2](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingObjects.html)) |
| S3 upload | Single `PUT`: up to 5 GB. Consider multipart at about 100 MB and use it for larger objects beyond the single-PUT limit. ([AWS 1](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html), [AWS 2](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html)) |
| S3 Standard availability | Designed for 99.99% availability. Check the SLA separately when comparing contractual commitments. ([AWS](https://aws.amazon.com/s3/storage-classes/)) |
| S3 Standard Durability | 99.999999999% (11 nines) |
| Lambda max timeout | 15 minutes for a standard event invocation. ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)) |
| Lambda max memory | 10,240 MB for a standard event function. ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)) |
| Lambda concurrent executions | Default regional quota is 1,000 and adjustable. New accounts can start with lower quotas. ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)) |
| SQS max message size | 1 MiB (1,048,576 bytes) natively, or supported Extended Clients can store up to 2 GB in S3. ([AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)) |
| SQS max retention | 14 days |
| SQS FIFO baseline throughput | 300 API calls/s per action per partition without high-throughput mode, or 3,000 messages/s with ten-message batches. High-throughput limits vary by Region. ([AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)) |
| SQS visibility timeout max | 12 hours |
| Kinesis shard sustained write capacity | 1 MB/s or 1,000 records/s per shard. Intermittent large records can be up to 10 MiB. ([AWS](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html)) |
| Kinesis shard read capacity | 2 MB/s shared polling throughput per shard. Enhanced fan-out gives each registered consumer up to 2 MB/s per shard. ([AWS 1](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 2](https://docs.aws.amazon.com/streams/latest/dev/enhanced-consumers.html)) |
| DynamoDB max item size | 400 KB |
| DynamoDB partition key value size | Up to 2,048 bytes. The sort key value limit is 1,024 bytes. ([AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html)) |
| RDS Multi-AZ failover | DB instance: typically 60–120 seconds. DB cluster: typically under 35 seconds. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-failover.html)) |
| Aurora regional failover with a replica | Typically under 60 seconds and often under 30 seconds. ([AWS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)) |
| Aurora storage auto-growth | Engine/version-specific, up to 256 TiB for supported versions. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_Limits.html)) |
| Aurora max read replicas | 15 |
| VPCs per region (default) | 5 (soft limit) |
| Subnet IPv4 reservations | Normally 5 addresses (first four and last). BYOIP has an exception. ([AWS](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)) |
| VPC IPv4 CIDR block | /28 (16 addresses) through /16 (65,536 addresses) per block. These are total address counts. ([AWS](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)) |
| NAT gateway bandwidth | Starts at 5 Gbps and can scale to 100 Gbps. Check gateway type and AZ topology. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)) |
| EC2 rack-level spread placement group | Up to 7 running instances per AZ per group. ([AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html)) |
| Route 53 Multi-Value max records | 8 |
| CloudFront footprint | AWS currently lists 750+ CloudFront PoPs, plus embedded PoPs. Check the CloudFront features page for current counts. ([AWS](https://aws.amazon.com/cloudfront/features/)) |
| Max rules per Security Group | 60 inbound \+ 60 outbound (default) |

## 

## 

## 

## **Final Exam-Day Tips**

| Tip | Detail |
| ----- | ----- |
| Check the response type | The SAA-C03 has single-answer multiple choice and multiple-response questions. Answer all required selections. Unanswered questions count as wrong and guessing has no penalty. ([AWS](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)) |
| 'Most cost-effective' clues | Look for: Spot (batch/fault-tolerant), Reserved (steady-state), S3 lifecycle, Lambda vs EC2, Fargate (no EC2 mgmt), Savings Plans. |
| 'Most operationally efficient' clues | Look for: managed services (RDS over EC2 DB), serverless, automation, IaC (CloudFormation), Systems Manager. |
| Check failure scope | Distribute across AZs or Regions according to the dependencies, workload, failure mode, and recovery objectives. ([AWS 1](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_fault_isolation_multiaz_region_system.html), [AWS 2](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)) |
| Security: least privilege first | Always choose the option with minimum required permissions. Roles \> Users. No hardcoded keys ever. |
| Read the question for scope | Is it in one account? One region? Multi-region? Global users? Each scope narrows which services apply. |
| Existing systems | Match compatibility and migration needs. Examples include Amazon MQ for supported brokers, MSK for Kafka, and DMS with schema conversion for compatible database migrations. ([AWS 1](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/welcome.html), [AWS 2](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html), [AWS 3](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_SchemaConversion.html)) |
| Use the current exam guide | Review the published domains and scope. Service names and availability can change. ([AWS](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)) |

| 🧠 Review the stated objectives: resilience maps to failure domains and recovery targets; performance to measured bottlenecks; cost to usage, pricing and the design that satisfies the requirements. ([AWS 1](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html), [AWS 2](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)) |
| :---- |

***Good luck on your AWS SAA exam\!*** **☁️**

---

[< Exam-Style Practice Questions](25-practice-questions.md) | [Back to README](../README.md)
