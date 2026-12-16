# **DynamoDB — The Serverless NoSQL Giant**

DynamoDB is deeply integrated across AWS. Know its consistency models, capacity modes, indexing, and streams cold.

## **DynamoDB Core Concepts**

| Concept | Detail | Exam Implication |
| ----- | ----- | ----- |
| Primary Key | Can be simple (Partition Key only) or composite (Partition Key \+ Sort Key) | Design partition key for uniform distribution — avoid hot partitions |
| Read consistency | Up to 4 KB, eventual reads consume one-half read unit and strong reads consume one. | Strong reads apply to base tables and LSIs, while GSIs support eventual reads. ([AWS 1](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html), [AWS 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)) |
| Capacity modes | Provisioned capacity or on-demand request-based billing | On-demand handles variable traffic but can throttle if demand significantly exceeds previous peaks or configured quotas. ([AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html)) |
| DynamoDB Streams | Ordered per item; keeps changes for 24 hours. Can invoke Lambda through an event-source mapping. | Kinesis Data Streams for DynamoDB is a separate change-data-capture integration. ([AWS 1](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/streamsmain.html), [AWS 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/kds.html)) |
| TTL | Eligible expired items are typically deleted within a few days. Source TTL deletes consume no write throughput, but replicated TTL deletes on MREC global tables consume write capacity in other Regions. | Filter expired items in reads if strict expiry matters. ([AWS 1](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html), [AWS 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/globaltables-CoreConcepts.html)) |
| DynamoDB Accelerator (DAX) | In-memory item and query caches; microsecond cached reads | Use the DAX-compatible client and cluster endpoint. Strong reads pass through to DynamoDB and are not cached. ([AWS 1](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.concepts.html), [AWS 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.client.html)) |
| Global tables | Multi-active replicas with default multi-Region eventual consistency (MREC) or multi-Region strong consistency (MRSC). MREC replication uses DynamoDB Streams; MRSC replication does not. | Choose by consistency and supported Regions. ([AWS 1](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html), [AWS 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/globaltables-CoreConcepts.html), [AWS 3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/global-tables-mrsc.html)) |
| Transactions | `TransactWriteItems` and `TransactGetItems` cover up to 100 distinct items across tables in the same account and Region, up to 4 MB per transaction. | ACID behavior applies in the originating Region. ([AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)) |

## **DynamoDB Indexes**

| Index Type | Created When | Key Structure | Read Consistency | Throughput | Use Case |
| ----- | ----- | ----- | ----- | ----- | ----- |
| LSI (Local Secondary Index) | Table creation only | Same partition key, alternate sort key | Supports strongly consistent reads | Shares table capacity | Query within the same partition with a different sort order. ([AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html)) |
| GSI (Global Secondary Index) | Creation or later | Alternate key schema | Eventually consistent only | Separate provisioned throughput when in provisioned mode | A query requires the index partition key. ([AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)) |

| 🧠 MNEMONIC: LSI \= Local \= Same partition key \= created at table Launch. GSI \= Global \= Greater flexibility \= can be added anytime, own capacity. |
| :---- |

---

[< Aurora - The Exam Favorite](09-aurora.md) | [Back to README](../README.md) | [ElastiCache - Caching Strategies >](11-elasticache.md)
