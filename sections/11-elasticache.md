# **ElastiCache — Caching Strategies**

| Strategy | How it Works | Best For | Risk |
| ----- | ----- | ----- | ----- |
| Lazy Loading (Cache-Aside) | Check cache → miss → fetch from DB → write to cache | Read-heavy, tolerance for stale data | Cache miss penalty (3 trips); stale data if DB changes without cache update |
| Write-through | Update the database and update the cache on the write path | Data freshness and frequently read data | Two writes, plus handling partial failure or invalidation. ([AWS](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)) |
| Write-Behind (Write-Back) | Write to cache first; async write to DB | Write-heavy workloads | Data loss if cache fails before DB write |
| Cache TTL | Items expire after N seconds | Prevent stale data buildup | Too short \= cache misses; too long \= stale data |

| ⚠️ EXAM TRAP: Use Valkey or Redis OSS for rich data types, pub/sub or replication. Memcached fits simple caching. Node-based Memcached has no backup support, but ElastiCache Serverless for Memcached supports snapshots. A cache snapshot and a durable primary database solve different requirements. ([AWS 1](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html), [AWS 2](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/backups.html), [AWS 3](https://aws.amazon.com/elasticache/redis-vs-memcached/)) |
| :---- |

| NEXT: SECTION 5 — NETWORKING: VPC, ROUTE 53, CLOUDFRONT & MORE |
| :---- |

---

[< DynamoDB - The Serverless NoSQL Giant](10-dynamodb.md) | [Back to README](../README.md) | [VPC - Virtual Private Cloud >](12-vpc.md)
