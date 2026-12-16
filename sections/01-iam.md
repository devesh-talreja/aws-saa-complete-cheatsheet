# **IAM — Identity & Access Management**

**What it is:** IAM is the global service that controls WHO can do WHAT to WHICH AWS resources. It is free, global (not region-specific), and foundational to every AWS architecture.

## **Core IAM Components**

| Component | What it is | Real-World Analogy | Key Exam Fact |
| ----- | ----- | ----- | ----- |
| User | A long-lived identity for a person or workload | An employee badge | Can have a password or access keys. Prefer federation for people and role credentials for workloads. ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)) |
| Group | A collection of IAM users | A department (HR, Dev, Finance) | Groups cannot be nested. Attach shared permissions to groups. Direct user policies are supported. ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)) |
| Role | An identity that trusted principals can assume | A visitor badge you wear and return | Assumption yields temporary STS credentials. `AssumeRole` supports 15 minutes up to the role's configured maximum (1–12 hours). Role chaining is capped at 1 hour. ([AWS](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)) |
| Policy | JSON document defining Allow/Deny for actions on resources | A rulebook/terms of service | Explicit Deny always wins over any Allow |
| STS | Security Token Service — issues temporary credentials | A temp-pass vending machine | AssumeRole, AssumeRoleWithWebIdentity, GetFederationToken |

## **IAM Policy Evaluation Logic**

Start with implicit deny. An applicable explicit deny wins. Which allows count depends on the policies, account relationship, and principal named in the resource policy. ([AWS 1](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html), [AWS 2](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html), [AWS 3](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html))

| Context | How access is evaluated |
| ----- | ----- |
| Same account | An allow can come from an identity policy or a resource policy. Applicable SCPs, resource control policies (RCPs), boundaries and session policies can limit the grant. ([AWS 1](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html), [AWS 2](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)) |
| Permissions boundary or session policy | Normally intersects with the identity grant. Some same-account resource grants made directly to an IAM user or session ARN can bypass an implicit deny in a boundary or session policy. Explicit denies still apply. ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)) |
| Cross-account access | A direct cross-account request generally needs an allow in both the trusted and trusting accounts. A role trust policy and caller authorization are evaluated when assuming a role across accounts. ([AWS 1](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html), [AWS 2](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)) |

## **IAM Roles — The Most Important IAM Concept for SAA**

Roles are used constantly in SAA exam scenarios. Learn to recognize WHEN to use a role vs other options.

| Scenario | Solution | Why Not Alternatives |
| ----- | ----- | ----- |
| EC2 instance needs to read S3 | Attach an IAM role through an EC2 instance profile | Use temporary role credentials rather than placing long-lived keys on the instance. ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)) |
| Lambda needs to write to DynamoDB | Execution Role on Lambda function | Same reasoning — roles provide temp creds automatically |
| Account A needs to access Account B's S3 | Assume a role in account B, or use an appropriately scoped bucket policy and caller permissions | Role-based and direct cross-account grants are both supported. ([AWS 1](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html), [AWS 2](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)) |
| Mobile app users (millions) need AWS access | Cognito Identity Pool \+ Web Identity Federation | Cannot create IAM user per customer — doesn't scale |
| On-prem employees need AWS access via AD | AWS IAM Identity Center with a supported Active Directory identity source | IAM Identity Center provides workforce access to AWS accounts and apps. ([AWS](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)) |
| Third-party audit needs read-only access | Role with External ID (Confused Deputy protection) | External ID prevents one tenant impersonating another |

## **IAM Policies: Inline vs Managed**

| Type | Description | When to Use | Exam Tip |
| ----- | ----- | ----- | ----- |
| AWS Managed Policy | Pre-built by AWS (e.g. AmazonS3ReadOnlyAccess) | Starting point, common use cases | Cannot modify; may be overly permissive |
| Customer Managed Policy | You create and maintain; reusable across entities | Production environments, least privilege | Version-controlled; best practice for shared policies |
| Inline Policy | Embedded directly in one user/role/group; deleted with entity | Strict 1:1 relationship needed | Hard to audit; generally discouraged |

## **Permission Boundaries**

**What it does:** Sets the maximum permissions that identity-based policies can grant an IAM user or role. Review direct same-account resource-policy grants when designing a permissions boundary. ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html))

**Use case:** Delegate IAM user or role creation while limiting the identity permissions developers can grant to the identities they create. The boundary enforces the ceiling you configure. ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html))

| 💡 TIP: For permissions granted by an identity policy, the policy and the boundary must both allow the action. See the resource-policy cases above. ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)) |
| :---- |

## **MFA & Security Best Practices**

| Practice | Details |
| ----- | ----- |
| Root Account | Enable MFA immediately; never use for day-to-day tasks; delete access keys |
| MFA Delete on S3 | Only the bucket owner's root user can enable it. MFA is required for permanent deletion of an object version or a change to the bucket's versioning state. ([AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiFactorAuthenticationDelete.html)) |
| Access key handling | Prefer temporary credentials. For use cases that require access keys, review last-used data, update keys when needed, and remove unused credentials. ([AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)) |
| Least Privilege | Start with minimal permissions and add as needed; use Access Advisor to see what's used |
| IAM Access Analyzer | Identifies resources shared outside your org/account (unintended public exposure) |

| 🧠 MNEMONIC: GRUELS for IAM entities: Groups, Roles, Users, External IDs, Limits (boundaries), STS. Everything in IAM connects to these six. |
| :---- |

| NEXT: SECTION 2 — COMPUTE: EC2, LAMBDA, CONTAINERS & MORE |
| :---: |

---

[Back to README](../README.md) | [EC2 - Elastic Compute Cloud >](02-ec2.md)
