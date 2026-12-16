# Frequently confused services · Part 2

```mermaid
flowchart TD
A["Compute requirement"] --> B["OS and instance control"]
    A --> C["Event-driven function"]
    A --> D["Container orchestration"]
    B --> E["EC2"]
    C --> F["Lambda"]
    D --> G["ECS or EKS"]
    G --> H["Fargate or supported nodes"]
```

| Comparison | Selection rule |
| --- | --- |
| EC2 vs Lambda vs Fargate | Virtual servers with OS control vs managed event functions vs serverless container compute. ([AWS 1](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html), [AWS 2](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html), [AWS 3](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html), [AWS 4](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html)) |
| RDS vs Aurora vs DynamoDB | Managed relational engines, Aurora's distributed shared storage, or key-value/document access. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html), [AWS 3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html)) |
| ECS vs EKS vs App Runner | AWS-native or Kubernetes orchestration. App Runner is closed to new customers; AWS suggests evaluating ECS Express Mode. ([AWS 1](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html), [AWS 2](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html), [AWS 3](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)) |
| CloudFormation vs CDK | CloudFormation provisions from declarative templates. CDK synthesizes those templates from source code. ([AWS 1](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html), [AWS 2](https://docs.aws.amazon.com/cdk/v2/guide/home.html)) |
| CloudWatch vs CloudTrail | Operational metrics/logs vs supported API and account activity. ([AWS 1](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS 2](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html), [AWS 3](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)) |

[Atlas index](../README.md)
