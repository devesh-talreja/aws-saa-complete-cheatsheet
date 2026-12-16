# Security, identity and compliance

```mermaid
flowchart TD
A["Security concern"] --> I["Identity and governance"]
    A --> D["Data protection"]
    A --> T["Threat and vulnerability detection"]
    A --> N["Traffic protection"]
    I --> C["CloudTrail and Config evidence"]
    T --> S["Security Hub CSPM findings"]
```

- IAM and IAM Identity Center govern access; Organizations defines account structure and guardrails. Review resource policies and identity policies together under IAM evaluation rules. ([AWS 1](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html), [AWS 2](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html), [AWS 3](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html))
- Use KMS or CloudHSM for key controls, ACM for certificates, Secrets Manager to rotate supported secrets and Macie to discover sensitive S3 data. ([AWS 1](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html), [AWS 2](https://docs.aws.amazon.com/cloudhsm/latest/userguide/hsm-types.html), [AWS 3](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html), [AWS 4](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html), [AWS 5](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html))
- GuardDuty detects threats, Inspector assesses vulnerabilities in supported workloads, and Security Hub CSPM consolidates posture findings. ([AWS 1](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html), [AWS 2](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html), [AWS 3](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html))
- WAF filters web requests, Shield protects against DDoS, Network Firewall inspects VPC traffic, and Firewall Manager centralizes eligible controls. ([AWS 1](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html), [AWS 2](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html), [AWS 3](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html), [AWS 4](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html))
- CloudTrail records supported activity and AWS Config records supported configurations. Artifact provides compliance reports. Audit Manager is closed to new customers. ([AWS 1](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html), [AWS 2](https://docs.aws.amazon.com/config/latest/developerguide/resource-config-reference.html), [AWS 3](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html), [AWS 4](https://docs.aws.amazon.com/audit-manager/latest/userguide/doc-history.html))

[Atlas index](../README.md)
