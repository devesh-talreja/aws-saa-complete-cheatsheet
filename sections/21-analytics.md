# **Analytics Services**

| Service | Purpose | Key Detail |
| ----- | ----- | ----- |
| Athena | Serverless queries | Query S3 and supported federated sources. On-demand scan charges and provisioned capacity are available. Use partitions and columnar formats to reduce bytes scanned. ([AWS 1](https://docs.aws.amazon.com/athena/latest/ug/what-is.html), [AWS 2](https://aws.amazon.com/athena/pricing/)) |
| Redshift | Managed columnar data warehouse | Provisioned and Serverless. Redshift Spectrum queries external tables on S3. RA3 separates compute from managed storage. ([AWS 1](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html), [AWS 2](https://docs.aws.amazon.com/redshift/latest/dg/c-using-spectrum.html)) |
| Amazon EMR | Managed frameworks such as Spark and Hadoop | Use transient clusters for suitable batch jobs and Spot task nodes when the workload tolerates interruption. ([AWS](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-plan-instances-guidelines.html)) |
| Glue | Managed ETL \+ Data Catalog | Serverless Spark ETL; Crawlers auto-discover schema; Data Catalog integrates with Athena/Redshift/EMR |
| AWS Quick Sight (formerly Amazon QuickSight) | Business intelligence in AWS Quick | Dashboards, SPICE and embedded analytics. Check the applicable pricing model. ([AWS](https://docs.aws.amazon.com/quick/latest/userguide/what-is.html)) |
| OpenSearch Service | Search and analytics | Supports OpenSearch and specified legacy Elasticsearch versions. OpenSearch Dashboards provides visualizations for OpenSearch. ([AWS](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)) |
| Lake Formation | Build, secure, govern data lake on S3 | Fine-grained access control on Glue Data Catalog; column/row level security; simplifies data lake setup |

---

[< Migration Services](20-migration.md) | [Back to README](../README.md) | [Application Integration and Orchestration >](22-app-integration.md)
