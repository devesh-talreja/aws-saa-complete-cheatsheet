# Serverless architecture

```mermaid
flowchart TD
U["App client"] --> A["API Gateway or AppSync"]
    U --> C["Cognito user pool"]
    C -. "Token" .-> A
    A --> L["Lambda or a supported backend"]
    L --> D["DynamoDB or Aurora Serverless"]
    L --> E["EventBridge or SNS"]
    E --> Q["SQS"]
    Q --> W["Workers or orchestration"]
```

| Layer | Design choice |
| --- | --- |
| Front door | API Gateway REST and HTTP features differ. AppSync provides GraphQL and Events APIs. Cognito identity pools are optional when clients need IAM credentials. ([AWS 1](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html), [AWS 2](https://docs.aws.amazon.com/appsync/latest/devguide/what-is-appsync.html), [AWS 3](https://docs.aws.amazon.com/appsync/latest/eventapi/event-api-welcome.html), [AWS 4](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)) |
| Compute | Lambda event functions handle supported, time-bounded invocations. Fargate runs containers orchestrated by ECS or eligible EKS configurations. ([AWS 1](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html), [AWS 2](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html), [AWS 3](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html)) |
| Data | Select S3 for objects, DynamoDB for key-value access, Aurora Serverless for compatible relational workloads or Redshift Serverless for warehousing. Timestream for LiveAnalytics is closed to new customers. ([AWS 1](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html), [AWS 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html), [AWS 4](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html), [AWS 5](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html)) |
| Async and observability | Use event routing, queues and Step Functions where appropriate. Use CloudWatch and OpenTelemetry-based instrumentation to observe behavior. ([AWS 1](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html), [AWS 2](https://docs.aws.amazon.com/sns/latest/dg/sns-fifo-topics.html), [AWS 3](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html), [AWS 4](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html), [AWS 5](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS 6](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html)) |

[Atlas index](../README.md)
