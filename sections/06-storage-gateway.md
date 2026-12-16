# **Storage Gateway**

Storage Gateway bridges on-premises infrastructure with AWS cloud storage. Critical for hybrid cloud exam scenarios.

| Gateway Type | Protocol | Backend Storage | Use Case |
| ----- | ----- | ----- | ----- |
| S3 File Gateway | NFS / SMB | Amazon S3 | Store files as S3 objects; on-prem apps accessing S3 via file protocol |
| FSx File Gateway (existing customers) | SMB | Amazon FSx for Windows File Server | Caches frequently accessed Windows files on-premises. AWS closed it to new customers. ([AWS](https://docs.aws.amazon.com/storagegateway/latest/APIReference/Welcome.html)) |
| Volume Gateway (Cached) | iSCSI block | S3 (primary) \+ local cache | Keep recently accessed data on-prem; rest in S3 — low latency for hot data |
| Volume Gateway (Stored) | iSCSI block | On-premises primary storage with asynchronous backups to AWS | Keep the full dataset locally and create point-in-time backups as EBS snapshots. ([AWS](https://docs.aws.amazon.com/storagegateway/latest/vgw/WhatIsStorageGateway.html)) |
| Tape Gateway | iSCSI VTL (Virtual Tape Library) | S3 / Glacier | Replace physical tape with virtual tapes; integrate with Veeam/Commvault |

| 🧠 MNEMONIC: S3 File Gateway presents NFS/SMB. Volume Gateway presents iSCSI block volumes. Tape Gateway presents an iSCSI virtual tape library. ([AWS 1](https://docs.aws.amazon.com/storagegateway/latest/APIReference/Welcome.html), [AWS 2](https://docs.aws.amazon.com/storagegateway/latest/vgw/WhatIsStorageGateway.html)) |
| :---- |

| NEXT: SECTION 4 — DATABASES: RDS, AURORA, DYNAMODB & MORE |
| :---: |

---

[< S3 - Simple Storage Service](05-s3.md) | [Back to README](../README.md) | [Database Selection Guide >](07-database-selection.md)
