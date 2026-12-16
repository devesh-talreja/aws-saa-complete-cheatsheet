# **Containers on AWS: ECS, EKS, Fargate**

Containers abstract the runtime environment. The exam asks which container platform fits the scenario.

| Service | Description | Launch Types | When to Choose |
| ----- | ----- | ----- | ----- |
| ECS (Elastic Container Service) | AWS-native container orchestration | Self-managed EC2, Fargate, ECS Managed Instances and an External launch type for ECS Anywhere | Choose ECS when you want AWS-native orchestration. ([AWS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html)) |
| EKS (Elastic Kubernetes Service) | Managed Kubernetes | EKS Auto Mode, EC2 node groups, Fargate or other supported compute options | Kubernetes API and ecosystem. ([AWS](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html)) |
| Fargate | Serverless compute for ECS tasks and supported EKS Pods | ECS launch type or capacity provider; EKS Fargate profiles select Pods | Run containers without managing the underlying EC2 instances. ([AWS 1](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html), [AWS 2](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html)) |
| AWS App Runner | Managed web app service from source code or a container image | Existing customers can continue to use it. Closed to new customers. | AWS recommends evaluating Amazon ECS Express Mode for new deployments or migrations. ([AWS](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)) |
| ECR (Elastic Container Registry) | Managed OCI-compatible container image registry | Private or public repositories through the respective ECR offerings | Store images used by ECS, EKS and other container platforms. ([AWS 1](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html), [AWS 2](https://docs.aws.amazon.com/AmazonECR/latest/public/what-is-ecr.html)) |

| ⚠️ EXAM TRAP: ECS and EKS orchestrate workloads. Fargate supplies serverless compute for supported tasks or Pods. ([AWS 1](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html), [AWS 2](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html)) |
| :---- |

| NEXT: SECTION 3 — STORAGE: S3, EBS, EFS, GLACIER & MORE |
| :---: |

---

[< AWS Lambda](03-lambda.md) | [Back to README](../README.md) | [S3 - Simple Storage Service >](05-s3.md)
