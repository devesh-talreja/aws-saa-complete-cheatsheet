# **Migration Services**

| Service | Migrates | Key Facts |
| ----- | ----- | ----- |
| AWS Database Migration Service (DMS) | Supported database sources and targets | Full load and change data capture where supported. Use DMS Schema Conversion or AWS SCT for appropriate heterogeneous migrations. ([AWS 1](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html), [AWS 2](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_SchemaConversion.html)) |
| AWS Server Migration Service (SMS, retired) | Historical VM migration service | AWS discontinued it in 2022. Consider AWS Transform MGN for server rehosting. ([AWS 1](https://awscli.amazonaws.com/v2/documentation/api/2.4.18/reference/sms/index.html), [AWS 2](https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html)) |
| AWS Transform MGN (formerly AWS Application Migration Service) | Supported physical, virtual and cloud servers | Continuous block-level replication and controlled cutover. ([AWS](https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html)) |
| AWS Snowball Edge (legacy) | Offline device-based transfers and edge compute | Closed to new customers. AWS announced December 31, 2026 end of support for devices in commercial Regions. ([AWS 1](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html), [AWS 2](https://aws.amazon.com/snowball/)) |
| AWS Snowmobile (retired) | Historical large-volume offline transfers | AWS lists end of support as March 14, 2024. ([AWS](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html)) |
| AWS DataSync | Online file and object transfers between supported sources and destinations | Basic or Enhanced mode determines supported configurations and whether an agent is required. ([AWS](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html)) |
| AWS Transfer Family | Managed business file transfer | Supports SFTP, FTPS, FTP and AS2 with compatible S3/EFS configurations. AS2 uses S3. ([AWS](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html)) |

| 💡 TIP: For a new offline migration, consider AWS Data Transfer Terminal or a partner option. For an online transfer, size the link and evaluate DataSync. ([AWS 1](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html), [AWS 2](https://aws.amazon.com/data-transfer-terminal/), [AWS 3](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html)) |
| :---- |

---

[< Core Architectural Patterns for SAA](19-architectural-patterns.md) | [Back to README](../README.md) | [Analytics Services >](21-analytics.md)
