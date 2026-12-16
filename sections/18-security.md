# **Security Services — Know Your Defense Layers**

| Service | What it Does | Layer | Exam Scenario |
| ----- | ----- | ----- | ----- |
| AWS WAF | HTTP request filtering through web ACLs | Layer 7; integrations include CloudFront, ALB, API Gateway REST APIs and AppSync | Match request attributes, SQLi or XSS signatures. ([AWS 1](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html), [AWS 2](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)) |
| AWS Shield Standard | Automatic protection against common network and transport-layer DDoS attacks at no additional charge | Protection varies by resource type | CloudFront and Route 53 provide broad protection against known infrastructure attacks. ([AWS](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)) |
| AWS Shield Advanced | Paid DDoS protections, response support and eligible cost protection | Supported resources include CloudFront, Route 53 hosted zones, eligible load balancers and Elastic IPs. Feature coverage varies. | Protect exposed applications from DDoS. ([AWS 1](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-protections-by-resource-type.html), [AWS 2](https://aws.amazon.com/shield/pricing/)) |
| AWS Firewall Manager | Centrally deploy and manage WAF rules, Shield Advanced, SGs, Network Firewall across org | Multi-account, Organizations-level | "apply WAF rules across all accounts", "organization-wide security policies" |
| Amazon GuardDuty | Threat detection using foundational CloudTrail management, VPC Flow Logs and DNS sources, plus optional plans such as S3 Protection and EKS Protection | Account and workload-level findings | Detect anomalous behavior. ([AWS 1](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html), [AWS 2](https://docs.aws.amazon.com/guardduty/latest/ug/s3-protection.html)) |
| Amazon Inspector | Automated vulnerability assessment for EC2, ECR images, Lambda functions | Workload-level CVEs | "scan EC2 for vulnerabilities", "container image scanning", "CVE detection" |
| Amazon Macie | ML-based PII/sensitive data discovery and classification in S3 | Data classification | "find PII in S3", "GDPR compliance", "sensitive data discovery" |
| AWS Security Hub CSPM | Aggregates supported findings and runs security posture checks | Cross-account and cross-service posture management | Review normalized findings. ([AWS](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)) |
| AWS Network Firewall | Managed stateful firewall (Suricata rules) for VPC — deep packet inspection | VPC level | "deep packet inspection", "IDS/IPS in VPC", "custom domain filtering" |
| Secrets Manager | Store, retrieve and rotate credentials | Supports managed rotation for eligible secrets and Lambda-based rotation where required | Rotate database credentials. ([AWS](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)) |
| Systems Manager Parameter Store | Configuration and encrypted SecureString values | Standard and Advanced tiers | Use Secrets Manager when automatic secret rotation is needed. ([AWS 1](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html), [AWS 2](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)) |
| KMS (Key Management Service) | Manage encryption keys | Key policies, permissions and envelope encryption | Choose a customer managed key when you need control over the key policy. ([AWS 1](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html), [AWS 2](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)) |
| CloudHSM | Dedicated hardware-backed key operations | `hsm1.medium` uses FIPS 140-2. `hsm2m.medium` supports FIPS 140-3 configurations. Check the HSM and cluster mode for compliance. | Hardware key protection. ([AWS](https://docs.aws.amazon.com/cloudhsm/latest/userguide/hsm-types.html)) |

| ⚠️ EXAM TRAP: Secrets Manager handles automatic rotation of eligible credentials. Parameter Store supports encrypted SecureString values and parameter policies. Check current pricing and tiers. ([AWS 1](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html), [AWS 2](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html), [AWS 3](https://aws.amazon.com/secrets-manager/pricing/)) |
| :---- |

| 🧠 MNEMONIC: GuardDuty \= Guard dog (threat DETECTION). Inspector \= Home inspector (vulnerability SCANNING). Macie \= Mac & Privacy (PII/data CLASSIFICATION). These are three different jobs: detect threats, find vulnerabilities, classify data. |
| :---- |

| NEXT: SECTION 9 — ARCHITECTURAL PATTERNS & DESIGN DECISIONS |
| :---: |

---

[< Monitoring Stack - CloudWatch, CloudTrail, Config](17-monitoring.md) | [Back to README](../README.md) | [Core Architectural Patterns for SAA >](19-architectural-patterns.md)
