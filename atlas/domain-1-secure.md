# Domain 1 · Design Secure Architectures (30%)

```mermaid
flowchart TD
A["Security requirements"] --> B["Secure access"]
    A --> C["Secure workloads"]
    A --> D["Secure data"]
    B --> E["Federation, roles and policy evaluation"]
    C --> F["Network controls and HTTP filtering"]
    D --> G["Encryption, classification and auditing"]
```

| Objective | Design choices |
| --- | --- |
| Secure access to resources | Use IAM Identity Center for workforce access, IAM roles for workloads and Organizations SCPs as guardrails. Cognito user pools authenticate app users; identity pools can supply IAM credentials. ([AWS 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html), [AWS 2](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), [AWS 3](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html), [AWS 4](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html), [AWS 5](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)) |
| Secure workloads and applications | Apply stateful security groups to resources and stateless network ACLs to subnets. Use WAF for HTTP request filtering and Shield for DDoS protections. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html), [AWS 3](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html), [AWS 4](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)) |
| Select data controls | Use ACM for supported TLS integrations, KMS for managed encryption keys, Macie for discovery in S3, and CloudTrail data events for object-level auditing. Use S3 Object Ownership and Block Public Access for ownership and public access controls. ([AWS 1](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html), [AWS 2](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html), [AWS 3](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html), [AWS 4](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html), [AWS 5](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html), [AWS 6](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)) |

[Atlas index](README.md)
