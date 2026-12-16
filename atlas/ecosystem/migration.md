# Migration services

```mermaid
flowchart TD
S["Source workload"] --> A["Servers"]
    S --> B["Databases"]
    S --> C["Files or objects"]
    A --> M["AWS Transform MGN"]
    B --> D["DMS with optional schema conversion"]
    C --> O["DataSync or Transfer Family"]
    C --> P["Data Transfer Terminal"]
```

- AWS Transform MGN continuously replicates supported server disks for rehosting. AWS Server Migration Service is retired. ([AWS 1](https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html), [AWS 2](https://awscli.amazonaws.com/v2/documentation/api/2.4.18/reference/sms/index.html))
- DMS migrates supported databases using full load and CDC as configured. Use DMS Schema Conversion or AWS SCT for supported schema conversion cases. ([AWS 1](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html), [AWS 2](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_SchemaConversion.html))
- DataSync moves file/object data online. Transfer Family exposes managed partner transfer protocols. AWS Data Transfer Terminal offers in-person physical upload. ([AWS 1](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html), [AWS 2](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html), [AWS 3](https://aws.amazon.com/data-transfer-terminal/))
- Snowmobile is retired. Snowball Edge is closed to new customers, and AWS announced end of commercial-Region device support on December 31, 2026. ([AWS 1](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html), [AWS 2](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html), [AWS 3](https://aws.amazon.com/snowball/))

[Atlas index](../README.md)
