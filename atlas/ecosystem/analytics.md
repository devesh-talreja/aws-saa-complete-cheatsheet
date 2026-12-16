# Analytics services

```mermaid
flowchart TD
I["Producers"] --> K["Kinesis Data Streams or Amazon MSK"]
    K --> F["Flink processing or Firehose delivery"]
    F --> S["S3 data lake"]
    S --> A["Athena, EMR or Redshift"]
    A --> Q["AWS Quick Sight"]
    G["Glue Data Catalog and Lake Formation"] -. "Catalog and govern" .-> S
```

| Need | Service |
| --- | --- |
| Stream records or video | Kinesis Data Streams or Amazon MSK for records; Kinesis Video Streams for video. ([AWS 1](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 2](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html), [AWS 3](https://docs.aws.amazon.com/kinesisvideostreams/latest/dg/what-is-kinesis-video.html)) |
| Process or deliver | Managed Service for Apache Flink for stream processing; Amazon Data Firehose for managed delivery. ([AWS 1](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html), [AWS 2](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)) |
| Catalog, prepare and govern | Glue for catalog and ETL; Lake Formation for lake permissions; Amazon DataZone for cataloging and sharing data across domains. ([AWS 1](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html), [AWS 2](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html), [AWS 3](https://docs.aws.amazon.com/datazone/latest/userguide/what-is-datazone.html)) |
| Query, warehouse or search | Athena for serverless query; EMR for data processing frameworks; Redshift for warehousing; OpenSearch for search and analytics. ([AWS 1](https://docs.aws.amazon.com/athena/latest/ug/what-is.html), [AWS 2](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-plan-instances-guidelines.html), [AWS 3](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html), [AWS 4](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)) |
| Orchestrate and visualize | Amazon MWAA runs managed Airflow environments. AWS Quick Sight, formerly Amazon QuickSight, creates dashboards and embedded BI. ([AWS 1](https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html), [AWS 2](https://docs.aws.amazon.com/quick/latest/userguide/what-is.html)) |

[Atlas index](../README.md)
