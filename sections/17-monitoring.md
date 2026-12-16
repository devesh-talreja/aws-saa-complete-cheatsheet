# **Monitoring Stack — CloudWatch, CloudTrail, Config**

| Service | What it monitors | What it stores | Exam Trigger Words |
| ----- | ----- | ----- | ----- |
| CloudWatch Metrics | CPU, network or custom metrics | Granularity and retention depend on resolution; rolled-up data is retained up to 15 months. | Monitor performance and trigger alarms. ([AWS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)) |
| CloudWatch Logs | AWS resource and application logs | Log groups can retain indefinitely or use a supported expiry setting from 1 to 3,653 days. | Centralize and query log events. ([AWS 1](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS 2](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutRetentionPolicy.html)) |
| CloudWatch Alarms | Triggered when metric crosses threshold | Actions: SNS, Auto Scaling, EC2 action | "notify when CPU \> 80%", "scale when latency \> 500ms" |
| Amazon EventBridge | Routes events to supported targets. EventBridge Scheduler handles scheduled invocations. | Event buses and schedules | React to state changes and run scheduled work. ([AWS 1](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html), [AWS 2](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)) |
| CloudTrail | Records supported API and account activity | Free event history covers 90 days of management events. Configure a trail or event data store and select relevant data events for object-level audit. | Audit API activity. ([AWS 1](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html), [AWS 2](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)) |
| AWS Config | Resource configuration changes \+ compliance rules | Configuration timeline; non-compliant alerts | "are resources compliant", "config drift", "remediation" |
| AWS X-Ray | Distributed traces, service maps and latency analysis | X-Ray SDKs and daemon entered maintenance on February 25, 2026. AWS recommends OpenTelemetry instrumentation. | Trace requests across services. ([AWS](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html)) |
| AWS Health Dashboard | AWS service health events affecting your account | Alerts for maintenance, degradation, etc. | "notified when AWS maintenance affects my instances" |

| ⚠️ EXAM TRAP: CloudTrail vs CloudWatch: CloudTrail \= WHO called what API (audit). CloudWatch \= HOW is the system performing (metrics/logs). Config \= IS the resource compliant with rules (configuration state). These are three different questions. |
| :---- |

---

[< Messaging and Event-Driven Architecture](16-messaging.md) | [Back to README](../README.md) | [Security Services - Know Your Defense Layers >](18-security.md)
