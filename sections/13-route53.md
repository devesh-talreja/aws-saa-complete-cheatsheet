# **Route 53 — DNS & Routing Policies**

Route 53 is AWS's DNS service. The SAA exam tests routing policies extensively — know which policy to pick in each scenario.

## **Route 53 Routing Policies**

| Policy | How it Works | Use Case | Exam Scenario Keyword |
| ----- | ----- | ----- | ----- |
| Simple | For a non-alias record with multiple values, returns all values in random order | Single record with one or more values | Use multivalue answer routing if you need Route 53 to return a health-checked subset. ([AWS 1](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-simple.html), [AWS 2](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-multivalue.html)) |
| Weighted | Selects records in proportion to weights (0–255) | A/B tests, blue/green, gradual migration | If all are zero, Route 53 routes equally. With health checks, zero-weight records can be considered if all positive-weight records are unhealthy. ([AWS](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-weighted.html)) |
| Latency-based | Routes to region with lowest network latency for user | Multi-region app, global users wanting fast response | "lowest latency", "fastest response for users globally" |
| Failover | Active-Passive; routes to secondary when primary health check fails | Disaster recovery, active-standby architecture | "failover", "DR", "primary fails → secondary" |
| Geolocation | Uses the location of the DNS query source or supplied client subnet information | Localized content and location-based steering | Configure a default for locations without a matching record. DNS steering alone does not enforce data residency. ([AWS](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html)) |
| Geoproximity | Routes based on location \+ optional bias to shift traffic toward/away from a region | Fine-grained geographic traffic shifts; expand/shrink region coverage | "shift more traffic to new region", "traffic engineering by geography" |
| Multivalue answer | Returns up to eight healthy records | DNS-level distribution | When all records are unhealthy, Route 53 can return up to eight unhealthy records. ([AWS](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-multivalue.html)) |
| IP-Based | Routes based on client IP CIDR blocks you define | Route ISP traffic to specific endpoints, cost optimization | "route specific IP ranges", "ISP-based routing" |

| ⚠️ EXAM TRAP: Geolocation matches defined geographic areas. Geoproximity uses estimated proximity and can apply a bias to shift coverage. ([AWS 1](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html), [AWS 2](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)) |
| :---- |

## **Route 53 Health Checks**

| Type | What it Checks |
| ----- | ----- |
| Endpoint health check | Distributed health checkers use HTTP, HTTPS or TCP and compare consecutive check results with the configured failure threshold. Route 53 considers the endpoint healthy if more than 18% of health checkers report it healthy. ([AWS](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html)) |
| Calculated health check | A parent check is healthy when the number of healthy child checks meets its configured threshold. ([AWS](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html)) |
| CloudWatch alarm | Evaluate the alarm's underlying data stream for a supported metric. Useful when public health checkers cannot directly reach the endpoint. ([AWS](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html)) |

## **Custom domain for API Gateway**

Create the custom domain in API Gateway first and associate an ACM certificate. For a public Regional endpoint, place the certificate in the API's Region. Then map the custom domain/path to the intended stage or configure supported routing rules. In the Route 53 public hosted zone, create an A Alias that points to the generated custom-domain endpoint. An edge-optimized REST endpoint instead uses its API Gateway-managed CloudFront distribution and a certificate in `us-east-1`. ([AWS 1](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-api-gateway.html), [AWS 2](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-regional-api-custom-domain-create.html), [AWS 3](https://docs.aws.amazon.com/apigateway/latest/developerguide/rest-api-mappings.html), [AWS 4](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-edge-optimized-custom-domain-name.html))

---

[< VPC - Virtual Private Cloud](12-vpc.md) | [Back to README](../README.md) | [CloudFront - Content Delivery Network >](14-cloudfront.md)
