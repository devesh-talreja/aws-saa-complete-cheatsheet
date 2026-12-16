# **Database Selection Guide**

Choosing the right database is a core SAA skill. The exam gives you a scenario and expects you to match it to the correct DB engine.

| Database | Type | Best For | Key Differentiators |
| ----- | ----- | ----- | ----- |
| RDS (MySQL, Postgres, etc.) | Relational (SQL) | Traditional OLTP, existing SQL apps | Managed; automated backups; Multi-AZ; Read Replicas |
| Aurora | Relational (MySQL/PostgreSQL compatibility) | High-performance OLTP, SaaS | Shared storage across three AZs; Aurora Serverless is available. AWS publishes up-to comparisons for selected workloads. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html), [AWS 2](https://aws.amazon.com/rds/aurora/)) |
| DynamoDB | NoSQL Key-Value \+ Document | High-scale internet apps, gaming, IoT, session data | Single-digit ms at any scale; serverless; global tables |
| ElastiCache (Valkey or Redis OSS) | In-memory cache | Session data, leaderboards, pub/sub | Sub-millisecond latency; snapshots and replication where supported. ([AWS 1](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html), [AWS 2](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/backups.html)) |
| ElastiCache (Memcached) | In-memory cache | Simple distributed cache | Node-based Memcached has no backup support. ElastiCache Serverless for Memcached supports snapshots. ([AWS 1](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html), [AWS 2](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/backups.html)) |
| Redshift | Columnar Data Warehouse (SQL) | OLAP, BI, analytics on large datasets | Columnar storage; MPP; Redshift Spectrum queries S3 |
| Neptune | Graph | Social networks, fraud detection, knowledge graphs | Gremlin and openCypher for property graphs. SPARQL for RDF. ([AWS](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html)) |
| DocumentDB | Document (MongoDB-compatible) | Content management, catalogs, user profiles | MongoDB API compatibility; managed; 6 copies like Aurora |
| Keyspaces | Wide Column (Cassandra-compatible) | IoT, time-series, high-write workloads | Serverless; CQL compatible; pay per request |
| Timestream | Time series | IoT metrics and time-series workloads | Timestream for LiveAnalytics is closed to new customers. Timestream for InfluxDB is a separate option. ([AWS](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html)) |
| Amazon QLDB (retired) | Ledger | Historical reference | End of support: July 31, 2025. ([AWS](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html)) |
| OpenSearch Service | Search and analytics | Log analysis, full-text search, dashboards | Supports OpenSearch and specified legacy Elasticsearch versions. Use OpenSearch Dashboards with OpenSearch. ([AWS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)) |

---

[< Storage Gateway](06-storage-gateway.md) | [Back to README](../README.md) | [RDS - Relational Database Service >](08-rds.md)
