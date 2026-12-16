# Frequently confused services · Part 3

```mermaid
flowchart TD
A["Code change"] --> B["Code repository"]
    B --> C["CodePipeline"]
    C --> D["CodeBuild"]
    C --> E["CodeDeploy"]
    D --> F["Build artifact"]
    F --> E
```

| Comparison | Selection rule |
| --- | --- |
| SageMaker AI vs Bedrock | SageMaker AI supports building, training and deploying ML models; Bedrock provides managed access to foundation models and generative AI capabilities. ([AWS 1](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html), [AWS 2](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)) |
| Athena vs Redshift vs EMR | Serverless query over data sources vs an analytics warehouse vs managed data processing frameworks. ([AWS 1](https://docs.aws.amazon.com/athena/latest/ug/what-is.html), [AWS 2](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html), [AWS 3](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-plan-instances-guidelines.html)) |
| WAF vs Shield vs Network Firewall vs Firewall Manager | HTTP filtering, DDoS defenses, VPC traffic inspection, and central management of eligible policies. ([AWS 1](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html), [AWS 2](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html), [AWS 3](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html), [AWS 4](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)) |
| Lambda vs Step Functions | Lambda invokes function code. Step Functions coordinates tasks, retries and branching across supported integrations. ([AWS 1](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html), [AWS 2](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)) |
| CI/CD | CodeCommit hosts Git repositories. CodeBuild runs builds. CodeDeploy deploys to supported targets. CodePipeline orchestrates delivery stages. ([AWS 1](https://docs.aws.amazon.com/codecommit/latest/userguide/welcome.html), [AWS 2](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html), [AWS 3](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html), [AWS 4](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)) |

[Atlas index](../README.md)
