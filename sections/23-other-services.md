# **Other Important Services**

| Service | Purpose | SAA Exam Angle |
| ----- | ----- | ----- |
| CloudFormation | Infrastructure as Code (IaC) — JSON/YAML templates | Reproducible infrastructure; drift detection; nested stacks for complex architectures; StackSets for multi-account/region |
| AWS CDK (Cloud Development Kit) | Define infrastructure with supported programming languages | Synthesizes CloudFormation templates. ([AWS 1](https://docs.aws.amazon.com/cdk/v2/guide/home.html), [AWS 2](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)) |
| Elastic Beanstalk | Managed application environments for supported platforms | RDS integration is optional. Manage a production database separately if it must have an independent lifecycle. ([AWS 1](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts.html), [AWS 2](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/AWSHowTo.RDS.html)) |
| AWS OpsWorks (retired) | Historical configuration management | OpsWorks reached end of life. Evaluate current Systems Manager tools for relevant operations. ([AWS 1](https://aws.amazon.com/blogs/mt/seamlessly-off-board-from-aws-opsworks-stacks-by-detaching-resources/), [AWS 2](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)) |
| Systems Manager (SSM) | Operate supported managed nodes | Run Command, Patch Manager, Session Manager shell access without inbound ports, and Parameter Store. ([AWS 1](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html), [AWS 2](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)) |
| AWS Organizations | Manage multiple accounts and OUs | SCPs constrain member-account permissions. They do not grant permissions or constrain the management account. ([AWS](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)) |
| AWS Control Tower | Set up and govern a multi-account landing zone | Integrates with AWS Organizations and IAM Identity Center. Controls and Account Factory support account governance. ([AWS 1](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html), [AWS 2](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)) |
| AWS Trusted Advisor | Checks six categories, including operational excellence | Full checks and API access with Business Support+, Enterprise Support or Unified Operations. Check special cases in AWS's plan documentation. ([AWS](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html)) |
| AWS Cost Explorer | Visualize and analyze AWS costs | Forecasts, reserved instance recommendations, savings plans recommendations |
| AWS Budgets | Set spending alerts and take action | Alert when cost \> threshold; trigger SNS or take action; budget for cost/usage/RI coverage |
| Cognito | User authentication and authorization for apps | User Pools \= user directory \+ auth (login). Identity Pools \= exchange tokens for AWS temp credentials. Often used together. |
| AWS Global Accelerator | Global network routing to applications | Provides static Anycast IPs and routes TCP/UDP via AWS. Standard accelerators select endpoints using health and configured traffic controls. ([AWS 1](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html), [AWS 2](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-health-check-options.html)) |
| AWS Outposts | AWS hardware in your data center | Same AWS APIs/tools on-premises; for low-latency local data processing or data residency requirements |
| AWS Wavelength | AWS infrastructure in participating telecommunications networks | Host latency-sensitive applications in Wavelength Zones, with parent-Region connections as configured. ([AWS](https://docs.aws.amazon.com/wavelength/latest/developerguide/what-is-wavelength.html)) |
| AWS Local Zones | Extend supported Regional AWS services closer to a metro area | Use for latency-sensitive workloads; observed latency depends on the workload and network path. ([AWS](https://docs.aws.amazon.com/local-zones/latest/ug/what-is-aws-local-zones.html)) |

| NEXT: SECTION 11 — THE 'WHICH ONE?' QUICK REFERENCE (COMMON CONFUSIONS) |
| :---: |

---

[< Application Integration and Orchestration](22-app-integration.md) | [Back to README](../README.md) | [Most-Confused Services and Concepts >](24-common-confusions.md)
