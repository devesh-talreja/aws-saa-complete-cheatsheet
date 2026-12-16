# **CloudFront — Content Delivery Network**

CloudFront is AWS's global CDN. Its network includes CloudFront points of presence, embedded points of presence and Regional Edge Caches. ([AWS](https://aws.amazon.com/cloudfront/features/))

## **CloudFront Key Concepts**

| Concept | Detail | Exam Implication |
| ----- | ----- | ----- |
| Origin | Where CloudFront fetches content (S3, ALB, EC2, API Gateway and other origins) | OAC works with compatible S3 bucket origins. An S3 website endpoint is a custom origin and does not support OAC. CloudFront VPC origins support eligible private ALB, NLB and EC2 origins. ([AWS 1](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html), [AWS 2](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html)) |
| Distribution | A CloudFront deployment with one or more origins and behaviors | One distribution can have multiple origins with different path patterns (e.g., /api/\* → ALB, /\* → S3) |
| Edge location | Global point of presence that serves viewers and may cache content | Check current network footprint and edge types on the CloudFront features page. ([AWS](https://aws.amazon.com/cloudfront/features/)) |
| Cache Behaviors | Rules for how CloudFront caches and routes requests based on path patterns | Order matters — more specific paths should be listed first |
| TTL | CloudFront uses origin `s-maxage`/`max-age` or `Expires`, bounded by cache policy minimum and maximum TTLs. Without origin caching headers it uses the default TTL. | A positive minimum TTL can cache content even when the origin sends `no-cache`, `no-store` or `private`. ([AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)) |
| OAC (Origin Access Control) | CloudFront signs origin requests and S3 grants `cloudfront.amazonaws.com` access in the bucket policy, scoped to the distribution | Use a compatible S3 origin and grant access only as intended. S3 Block Public Access can stay enabled. ([AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)) |
| Signed URLs / signed cookies | Expiring bearer access to matching private content using trusted key groups | Signed URLs suit individual URLs; signed cookies suit multiple restricted files or cases where URLs must stay unchanged. ([AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html)) |
| WAF Integration | AWS WAF on CloudFront protects globally at edge | Stops attacks before they reach origin; geo-blocking, rate limiting, SQL injection protection |
| Lambda@Edge / CloudFront Functions | CloudFront Functions for lightweight viewer logic; Lambda@Edge for supported viewer or origin events and more capabilities | CloudFront Functions: submillisecond, up to 2 MB memory. Lambda@Edge: up to 30 seconds, with 128 MB at viewer events and up to 10,240 MB at origin events. ([AWS 1](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html), [AWS 2](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-limits.html)) |
| Field-level encryption | Encrypt selected sensitive fields in HTTPS POST requests at the edge | Only components with the associated private key can decrypt the fields. ([AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/field-level-encryption.html)) |

| 💡 TIP: CloudFront is a CDN. S3 Transfer Acceleration uses AWS edge infrastructure for long-distance transfers to and from S3 over an accelerated endpoint. ([AWS 1](https://aws.amazon.com/cloudfront/features/), [AWS 2](https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html)) |
| :---- |

| NEXT: SECTION 6 — LOAD BALANCING: ALB, NLB, GWLB & ELB COMPARISON |
| :---: |

---

[< Route 53 - DNS and Routing Policies](13-route53.md) | [Back to README](../README.md) | [Elastic Load Balancing - Three Types Compared >](15-load-balancing.md)
