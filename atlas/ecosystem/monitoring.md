# Monitoring and observability

```mermaid
flowchart TD
A["Applications and infrastructure"] --> M["CloudWatch metrics and logs"]
    A --> T["OpenTelemetry traces"]
    A --> V["CloudTrail activity"]
    A --> C["AWS Config changes"]
    M --> E["CloudWatch alarms"]
    T --> X["X-Ray or CloudWatch tracing views"]
    V --> B["EventBridge event rules"]
```

- CloudWatch collects metrics and logs, runs alarms and can monitor endpoints with Synthetics canaries. Managed Grafana visualizes supported data sources. ([AWS 1](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS 2](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutRetentionPolicy.html), [AWS 3](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html), [AWS 4](https://docs.aws.amazon.com/grafana/latest/userguide/what-is-Amazon-Managed-Service-Grafana.html))
- CloudTrail event history covers recent management activity. Configure data events explicitly for object-level audit. AWS Config records supported resource changes and evaluates rules. ([AWS 1](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html), [AWS 2](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html), [AWS 3](https://docs.aws.amazon.com/config/latest/developerguide/resource-config-reference.html))
- Route matching events through EventBridge. Prefer OpenTelemetry for new tracing instrumentation; X-Ray SDKs and daemon are in maintenance. ([AWS 1](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html), [AWS 2](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html))
- CloudWatch Evidently reached end of support in 2025. Systems Manager Incident Manager and Audit Manager are closed to new customers. ([AWS 1](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html), [AWS 2](https://docs.aws.amazon.com/incident-manager/latest/userguide/incident-manager-availability-change.html), [AWS 3](https://docs.aws.amazon.com/audit-manager/latest/userguide/doc-history.html))

[Atlas index](../README.md)
