# **RDS — Relational Database Service**

## **RDS Multi-AZ deployments vs read replicas**

| Feature | Multi-AZ DB instance | Multi-AZ DB cluster | Read replica |
| ----- | ----- | ----- | ----- |
| Primary use | Regional HA | Regional HA and read scaling | Read scaling or supported cross-Region DR |
| Layout | One primary and one synchronous standby in a different AZ | One writer and two readable standby instances across three AZs, with semisynchronous replication | Engine-dependent asynchronous replication to a separate instance. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)) |
| Read traffic | Serve from primary | Serve reads from reader instances/endpoints | Direct read traffic to a replica endpoint. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)) |
| Failover | Automatic; typically 60–120 seconds | Automatic; typically under 35 seconds | Promote a read replica to make it writable. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-failover.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)) |

A Multi-AZ **DB instance** standby cannot serve reads. A Multi-AZ **DB cluster** has readable standby instances. Aurora clusters have their own shared-storage architecture. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html), [AWS 4](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-failover.html), [AWS 5](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html))

## **RDS Backup & Restore**

| Feature | Details |
| ----- | ----- |
| Automated backups | RDS maintains storage backups and transaction logs for point-in-time recovery within the configured retention period, up to 35 days. ([AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)) |
| Manual snapshots | Retained until deleted. Copy to another Region and share eligible snapshots with another account. Encrypted and automated snapshots have additional restrictions. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CopySnapshot.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ShareSnapshot.html)) |
| Snapshot restore | Restores to a new DB instance with its own endpoint. Update clients or DNS as needed. ([AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RestoreFromSnapshot.html)) |
| RDS Backup window | Configure during low-traffic period. I/O may be briefly suspended for single-AZ. |
| Deletion protection | Enable to prevent accidental deletion. Must disable before terminating. |


---

[< Database Selection Guide](07-database-selection.md) | [Back to README](../README.md) | [Aurora - The Exam Favorite >](09-aurora.md)
