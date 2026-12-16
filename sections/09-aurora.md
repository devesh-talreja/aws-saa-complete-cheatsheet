# **Aurora — The Exam Favorite**

Aurora is AWS's own cloud-native relational database. It appears frequently because of its unique architecture.

## **Aurora Architecture Highlights**

| Feature | Aurora | Standard RDS |
| ----- | ----- | ----- |
| Storage | Shared cluster volume, with six storage copies across three AZs. Storage grows automatically up to the engine/version limit, up to 256 TiB for supported versions. | Storage architecture and limits depend on engine and deployment type. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_Limits.html), [AWS 4](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)) |
| Read replicas | Up to 15 Aurora Replicas per cluster. | Engine-specific limits. RDS for MySQL supports up to 15 same-Region replicas per DB instance. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_MySQL.Replication.ReadReplicas.html)) |
| Failover | With an available Aurora Replica, typically under 60 seconds and often under 30 seconds. | A Multi-AZ DB instance typically fails over within 60–120 seconds. Multi-AZ DB clusters have different targets. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-failover.html)) |
| Backtrack | Aurora MySQL only, on supported clusters configured with Backtrack. The configured target window can be up to 72 hours; the actual window may be shorter. | Use supported backup or point-in-time restore options. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Managing.Backtrack.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)) |
| Aurora Serverless (v2) | Scales compute in fractions of an ACU within a configured range. Check engine/version requirements for scaling to zero. | RDS instance sizing and elasticity depend on deployment and engine. ([AWS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)) |
| Global Database | One primary Region plus up to 10 read-only secondary Regions. Asynchronous replication supports local reads and cross-Region recovery. | Supported RDS engines can use cross-Region read replicas. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)) |

| 💡 TIP: Aurora Global Database can provide typical cross-Region RPO measured in seconds and RTO on the order of minutes. Planned switchover can avoid data loss. Unplanned failover can lose changes within replication lag. Validate end-to-end recovery targets. ([AWS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html)) |
| :---- |

---

[< RDS - Relational Database Service](08-rds.md) | [Back to README](../README.md) | [DynamoDB - The Serverless NoSQL Giant >](10-dynamodb.md)
