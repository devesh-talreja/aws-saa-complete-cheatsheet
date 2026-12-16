# Domain 4 · Design Cost-Optimized Architectures (20%)

```mermaid
flowchart TD
A["Workload requirements"] --> B["Measure usage and cost"]
    B --> C["Choose storage tiers"]
    B --> D["Right-size compute"]
    B --> E["Choose DB capacity"]
    B --> F["Trace network flows"]
    C --> G["Recheck total cost"]
    D --> G
    E --> G
    F --> G
```

| Area | Compare |
| --- | --- |
| Storage | S3 access patterns, object sizes and lifecycle fees; EBS capacity, IOPS and throughput. ([AWS 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html), [AWS 2](https://aws.amazon.com/s3/pricing/), [AWS 3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html), [AWS 4](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)) |
| Compute | On-Demand for flexible usage, Spot for interruption-tolerant work, and commitments for usage you can justify. Size against measured demand. ([AWS 1](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html), [AWS 2](https://aws.amazon.com/savingsplans/compute-pricing/), [AWS 3](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html)) |
| Databases | Compare RDS Reserved Instances and Database Savings Plans for eligible usage; model DynamoDB billing mode and peak throughput. ([AWS 1](https://aws.amazon.com/rds/reserved-instances/), [AWS 2](https://aws.amazon.com/savingsplans/database-pricing/), [AWS 3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html)) |
| Networking | Price the specific Region, AZ and service path. NAT processing, endpoint fees and cross-AZ or cross-Region transfer can differ. ([AWS 1](https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html), [AWS 3](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)) |
| Cost tools | Review historical data in Cost Explorer or Cost and Usage Reports. Configure thresholds in Budgets. ([AWS 1](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html), [AWS 2](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html), [AWS 3](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)) |

[Atlas index](README.md)
