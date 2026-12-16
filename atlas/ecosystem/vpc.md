# Two-AZ VPC architecture

```mermaid
flowchart TD
I["Internet clients"] --> G["Internet gateway"]
    G --> A["One internet-facing ALB in two public subnets"]
    A --> E1["Private app subnet · AZ A"]
    A --> E2["Private app subnet · AZ B"]
    E1 --> D["Multi-AZ database in private DB subnets"]
    E2 --> D
    E1 -. "Public outbound route" .-> N["Regional NAT or each AZ's zonal NAT"]
    E2 -. "Public outbound route" .-> N
    E1 -. "Service prefix route" .-> V["S3 or DynamoDB gateway endpoint"]
    E2 -. "Service prefix route" .-> V
```

| Control | What it does |
| --- | --- |
| Public entry | An internet-facing ALB uses public subnets across AZs. Application targets can remain in private subnets. ([AWS 1](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html), [AWS 3](https://docs.aws.amazon.com/autoscaling/ec2/userguide/disaster-recovery-resiliency.html)) |
| Egress | Use a regional NAT gateway for supported public NAT or deploy a zonal public NAT gateway in each applicable AZ. Associate gateway endpoints with the desired route tables. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html), [AWS 3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html), [AWS 4](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html)) |
| Interface endpoints | Use PrivateLink interface endpoints where supported. They use private ENIs and optionally private DNS. S3 supports both endpoint models. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)) |
| Traffic controls | Add app inbound rules from the ALB security group and database inbound rules from the application security group as appropriate. Network ACLs are stateless and must allow both directions. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html)) |
| Database | A Multi-AZ DB instance has an unreadable standby; a Multi-AZ DB cluster has two readable standby instances. ([AWS 1](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [AWS 2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)) |

[Atlas index](../README.md)
