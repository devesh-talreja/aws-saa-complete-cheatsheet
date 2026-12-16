# **Core Architectural Patterns for SAA**

## **1\. Highly Available Web Application (The Classic Pattern)**

This pattern appears in some form in nearly every SAA exam. Know it cold.

| Layer | Service(s) | Why |
| ----- | ----- | ----- |
| DNS | Route 53 | A single-Region workload can point to the regional entry point. Multi-Region workloads can use suitable latency or failover routing. ([AWS](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)) |
| CDN | CloudFront | Cache static assets; reduce origin load; SSL termination at edge |
| Load Balancer | ALB (Multi-AZ) | Distribute traffic across AZs; path-based routing; health checks |
| Web Tier | EC2 in ASG across 2+ AZs (or ECS/Fargate) | Horizontal scaling; AZ fault tolerance |
| App tier | EC2 Auto Scaling across AZs or Lambda for supported workloads | Attach a Lambda VPC configuration when the function needs private resources. ([AWS 1](https://docs.aws.amazon.com/autoscaling/ec2/userguide/disaster-recovery-resiliency.html), [AWS 2](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)) |
| Cache | ElastiCache for Valkey or Redis OSS with suitable replication | Cache repeated database reads or store ephemeral session data. ([AWS 1](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html), [AWS 2](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)) |
| Database | Aurora with replicas, an RDS Multi-AZ DB cluster, or a Multi-AZ DB instance with read replicas as needed | Match writer failover and read scaling to the deployment type. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)) |
| Storage | S3 for static assets and uploads | Durable, scalable object storage outside EC2 |
| Secrets | Secrets Manager or Parameter Store | No hardcoded credentials anywhere |
| Network | VPC subnet roles and outbound connectivity | Use zonal NAT with same-AZ routes or regional NAT where supported. Use VPC endpoints for eligible private service calls. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html), [AWS 3](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)) |

## **2\. Serverless Architecture Pattern**

| Layer | Service | Notes |
| ----- | ----- | ----- |
| API layer | API Gateway REST or HTTP API | HTTP API has simpler, lower-priced request options. Select REST when you need its usage plans, API keys, private endpoints or WAF integration. ([AWS 1](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html), [AWS 2](https://aws.amazon.com/api-gateway/pricing/)) |
| Compute | Lambda | Functions triggered by API GW; 15 min max; stateless |
| Database | DynamoDB (serverless) | On-Demand capacity; single-digit ms; no server management |
| Cache | DAX for DynamoDB or ElastiCache | DAX serves eligible cached reads through its client. ElastiCache offers general-purpose caching. ([AWS 1](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.concepts.html), [AWS 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.client.html), [AWS 3](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html)) |
| Auth | Cognito User Pools and optional Identity Pools | User pools issue application tokens. Identity pools dispense temporary role credentials when clients need direct access to AWS resources. ([AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)) |
| Storage | S3 | Store files; trigger Lambda on upload |
| Events | EventBridge or SNS \+ SQS | Async workflows between Lambda functions |
| CDN | CloudFront | Serve SPA (React/Vue) from S3 \+ API calls via CloudFront |

| 💡 TIP: REST APIs support features such as per-client usage plans, request validation, WAF and edge-optimized endpoints. Compare costs for the Region and request volume after matching features. ([AWS 1](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html), [AWS 2](https://aws.amazon.com/api-gateway/pricing/)) |
| :---- |

## **3\. Disaster Recovery Patterns — RTO/RPO Decision**

RTO measures acceptable recovery time. RPO measures acceptable data loss expressed in time. The figures below are illustrative. Test the entire workload's recovery path. ([AWS](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html))

| Strategy | RTO | RPO | Cost | How it Works |
| ----- | ----- | ----- | ----- | ----- |
| Backup & restore | Hours, workload-dependent | Hours or less with frequent or continuous backups | Typically lowest | Restore data and recreate the workload in the recovery location. ([AWS](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)) |
| Pilot light | Tens of minutes | Minutes | Low | Replicate data and keep core resources available. Deploy or start missing application infrastructure during recovery. ([AWS](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)) |
| Warm Standby | Minutes | Seconds to minutes | Medium | Scaled-down full environment running; scale to production size during DR. |
| Multi-site active/active | Potentially near zero | Potentially near zero | Typically highest | Multiple Regions serve production. Data consistency, regional dependencies and traffic shifts determine recovery behavior. ([AWS](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)) |

| 🧠 MNEMONIC: BR-PP-WS-AA: Backup-Restore (hours), Pilot-light (minutes), Warm-Standby (minutes, more ready), Active-Active (near zero). Cost goes UP as RTO/RPO goes DOWN. |
| :---- |

## **4\. Data Lake Architecture Pattern**

| Layer | Services | Purpose |
| ----- | ----- | ----- |
| Ingestion | Kinesis Data Streams, Amazon Data Firehose, AWS DMS or DataSync | Collect streams, database changes or file/object data. ([AWS 1](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 2](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html), [AWS 3](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html), [AWS 4](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html)) |
| Storage (raw) | S3 partitioned by source/date as needed | Raw landing zone. Configure S3 Object Lock if your requirements call for immutable objects. ([AWS 1](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html), [AWS 2](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)) |
| Catalog | AWS Glue Data Catalog | Metadata store; tables schemas; partitions |
| ETL/Transform | AWS Glue (Spark jobs), Lambda | Clean, transform, enrich data |
| Storage (Curated) | S3 (Parquet/ORC format) | Transformed data ready for analysis |
| Query | Amazon Athena (SQL on S3) | Serverless; pay per query; no DB provisioning |
| Visualization | AWS Quick Sight (formerly Amazon QuickSight) | BI dashboards and embedded analytics. ([AWS](https://docs.aws.amazon.com/quick/latest/userguide/what-is.html)) |
| Warehouse | Redshift (for complex OLAP) | For heavy analytics workloads; Redshift Spectrum queries S3 directly |

## **5\. Event-Driven Decoupled Architecture**

**Pattern:** Producers emit events through an EventBridge event bus or SNS topic. Consumers process events independently and depend on a shared event schema. ([AWS 1](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html), [AWS 2](https://docs.aws.amazon.com/sns/latest/dg/sns-fifo-topics.html))

| Scenario | Pattern | Services |
| ----- | ----- | ----- |
| Order placed → notify inventory, billing, and shipping simultaneously | Fan-out | SNS → 3 SQS queues (one per service) |
| Batch processing with retry on failure | Queue \+ Worker | SQS (Standard) → ASG of workers → DLQ for failures |
| React to CloudTrail API events (e.g., non-compliant resource created) | Event rule | EventBridge rule matching event pattern → Lambda remediation |
| Process uploaded files asynchronously | S3 event and queue | S3 can notify Standard SQS directly. Use EventBridge to route an S3 event to SQS FIFO. ([AWS 1](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html), [AWS 2](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)) |
| Microservice workflow with compensation | Step Functions | Step Functions state machine orchestrating Lambda steps with error handling |

## **6\. Well-Architected Framework — 6 Pillars**

| Pillar | Core Question | Key AWS Tools |
| ----- | ----- | ----- |
| Operational Excellence | How do you run and monitor systems to deliver business value? | CloudFormation (IaC), CloudWatch, AWS Config, X-Ray, Systems Manager |
| Security | How do you protect information and systems? | IAM, KMS, CloudTrail, GuardDuty, Shield, WAF, Macie, Security Hub |
| Reliability | How do you recover from failures and meet demand? | Route 53, Auto Scaling, Multi-AZ/Multi-Region, Backups, Circuit Breakers |
| Performance Efficiency | How do you use resources efficiently? | Auto Scaling, Lambda, ElastiCache, CloudFront, Graviton instances |
| Cost Optimization | How do you avoid unnecessary costs? | Reserved/Spot Instances, S3 Intelligent-Tiering, Trusted Advisor, Cost Explorer, Savings Plans |
| Sustainability | How do you minimize environmental impact? | Graviton (better performance/watt), serverless, right-sizing, Managed Services |

| NEXT: SECTION 10 — ADDITIONAL SERVICES: MIGRATION, ANALYTICS, ML & MORE |
| :---: |

---

[< Security Services - Know Your Defense Layers](18-security.md) | [Back to README](../README.md) | [Migration Services >](20-migration.md)
