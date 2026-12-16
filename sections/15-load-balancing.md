# **Elastic Load Balancing — Three Types Compared**

Knowing WHICH load balancer to pick is a key SAA skill. The exam describes a requirement and expects you to match it.

| Feature | ALB (Application) | NLB (Network) | GWLB (Gateway) |
| ----- | ----- | ----- | ----- |
| OSI layer | Layer 7 | Layer 4 | Layer 3 (IP). ([AWS 1](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/gateway-load-balancers.html), [AWS 2](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-listeners.html)) |
| Protocol | HTTP/HTTPS listeners, with WebSocket and supported gRPC traffic | TCP, TLS, UDP, TCP_UDP, QUIC and TCP_QUIC listeners | GENEVE over UDP port 6081 between GWLB and appliances. ([AWS 1](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-listeners.html), [AWS 2](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/gateway-load-balancers.html)) |
| Performance | High throughput; some latency | Extreme performance; millions of req/sec; ultra-low latency | Transparent to traffic; used for appliances |
| Health checks | HTTP/HTTPS-based | TCP, HTTP, HTTPS | TCP, HTTP, HTTPS |
| Target types | Instance, IP and Lambda target types; ECS can register supported targets | Instance, IP and ALB target types | Instance and IP target types for virtual appliances. ([AWS 1](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html), [AWS 2](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-target-groups.html), [AWS 3](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/target-groups.html)) |
| Sticky sessions | Cookie-based | Source-IP stickiness where supported; unavailable on TLS listeners | Flow affinity, rather than application session cookies. ([AWS 1](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html), [AWS 2](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-target-group-attributes.html), [AWS 3](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/gateway-load-balancers.html)) |
| WebSocket | Native support | Yes (Layer 4 pass-through) | N/A |
| Fixed IP | DNS endpoint; use an NLB target pattern when static IPs are required | One static address per enabled AZ; an internet-facing NLB can use an Elastic IP per enabled AZ | Appliance insertion is through a GWLB endpoint. ([AWS 1](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/network-load-balancers.html), [AWS 2](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/gateway-load-balancers.html)) |
| Use case | Web apps, microservices, content routing | TCP apps, gaming, IoT, NLB → ALB pattern | Deploy 3rd-party virtual appliances (Palo Alto, Fortinet) |
| Exam keyword | "HTTP routing", "host/path-based routing", "microservices", "Lambda" | "static IP", "TCP", "extreme performance", "UDP", "gaming" | "intrusion detection", "firewall appliance", "security inspection" |

| ⚠️ EXAM TRAP: An NLB exposes static addresses per enabled AZ and can use an ALB as a target to preserve downstream Layer 7 routing. Configure the supported listener and target protocol. ([AWS 1](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/network-load-balancers.html), [AWS 2](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/application-load-balancer-target.html)) |
| :---- |

## **ALB Advanced Routing Features**

| Feature | Description | Example |
| ----- | ----- | ----- |
| Host-based routing | Route based on HTTP Host header | api.example.com → API Target Group; app.example.com → App Target Group |
| Path-based routing | Route based on URL path | /images/\* → Image servers; /api/\* → API servers |
| HTTP header routing | Route based on any HTTP header value | User-Agent: iPhone → mobile backend |
| HTTP method routing | Route based on GET/POST/PUT etc. | POST /orders → Order service TG |
| Query string routing | Route based on query string parameters | ?platform=mobile → Mobile TG |
| Fixed response | ALB can return a 2xx, 4xx or 5xx response directly | Example: a 503 maintenance response. ([AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html)) |
| Redirect action | ALB can return a 301 or 302 redirect | Example: HTTP to HTTPS. ([AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html)) |
| Lambda target | ALB invokes Lambda directly as target | Serverless web apps behind ALB |

## **Connection Draining / Deregistration Delay**

**What it is:** ALB stops sending new requests to a deregistering target and lets in-flight requests drain during the configured deregistration delay (0–3,600 seconds, default 300). Health-check failure is a separate condition. If every registered target is unhealthy, ALB can fail open and route to all of them. ([AWS 1](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html), [AWS 2](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html))

**Exam tip:** If the question says 'long-running uploads are being interrupted during deployments' → increase deregistration delay. If it says 'deployments are slow because instances stay in draining state too long' → decrease the delay.

| NEXT: SECTION 7 — MESSAGING: SQS, SNS, EVENTBRIDGE, KINESIS & MORE |
| :---: |

---

[< CloudFront - Content Delivery Network](14-cloudfront.md) | [Back to README](../README.md) | [Messaging and Event-Driven Architecture >](16-messaging.md)
