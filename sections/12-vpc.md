# **VPC — Virtual Private Cloud**

VPC is your private network in AWS. The exam tests VPC design constantly — subnets, routing, security, and connectivity patterns.

## **VPC Fundamentals**

| Component | Description | Key Facts |
| ----- | ----- | ----- |
| VPC | Logically isolated network spanning the Region's AZs | Default quota: 5 VPCs per Region, adjustable. An IPv4 VPC CIDR block can range from /16 to /28. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)) |
| Subnet | AZ-specific subdivision of a VPC | A public subnet routes to an internet gateway. IPv4 subnets normally reserve their first four and last addresses. ([AWS](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)) |
| Internet gateway (IGW) | Allows communication with the internet for eligible resources | For public IPv4 access, the subnet requires an IGW route and the resource requires a public IPv4 address. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)) |
| NAT gateway | Initiates outbound connections from private workloads, with return traffic allowed | A public zonal NAT gateway uses a public subnet and Elastic IP. A regional NAT gateway can expand across AZs, uses one regional ID, and supports public NAT. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)) |
| Route Table | Rules directing traffic based on destination CIDR | Each subnet associates with one RT; subnets without explicit association use main RT |
| Security group (SG) | Stateful, allow-only firewall for associated resources and network interfaces | A newly created custom SG starts without inbound rules. The VPC's default SG permits inbound traffic from resources associated with that same group. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/default-security-group.html)) |
| Network ACL (NACL) | Stateless subnet firewall with allow/deny rules | Permit the return traffic explicitly. Ephemeral port ranges depend on the clients and workloads. Lowest rule number wins first. ([AWS](https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html)) |
| VPC peering | Private routing between VPCs, including supported cross-account and cross-Region connections | Non-transitive; overlapping IPv4 CIDR blocks are not supported. Configure routes on both sides. ([AWS](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)) |
| VPC endpoints | Private connectivity to supported services and resources | S3 and DynamoDB support free gateway endpoints and also offer interface endpoints. Interface endpoints have their own pricing and reachability model. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html), [AWS 3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html)) |

| ⚠️ EXAM TRAP: For zonal NAT, place a public NAT gateway in each serving AZ and route through the local gateway. A regional NAT gateway can provide public NAT across AZs without a NAT gateway in each public subnet. Review how it expands into new AZs. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)) |
| :---- |

## **Security Group vs NACL — The Classic Comparison**

| Property | Security Group | Network ACL (NACL) |
| ----- | ----- | ----- |
| Level | Associated resource or network interface (ENI) | Subnet. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html)) |
| State | STATEFUL — return traffic auto-allowed | STATELESS — must allow both directions |
| Rules | Allow only (whitelist) | Allow AND Deny |
| Evaluation | All rules evaluated together | Rules evaluated in numerical order (lowest first); first match wins |
| Default behavior | New custom SG: no inbound rules and allow outbound by default. Default VPC SG also allows traffic from members of the same SG. | The default VPC NACL permits all traffic. A new custom NACL initially denies all traffic. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/default-security-group.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html), [AWS 3](https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html)) |
| Use case | Primary security control per workload | Additional subnet-level control, such as blocking a specific CIDR. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html)) |

| 💡 TIP: Security Groups can reference other Security Groups by ID (not CIDR). This is powerful: allow inbound from 'sg-webserver' to 'sg-database' without knowing IP addresses. This is the correct pattern for tiered application security. |
| :---- |

## **VPC Connectivity Options**

| Option | Use Case | Key Characteristics |
| ----- | ----- | ----- |
| VPC Peering | Connect 2 VPCs directly | Non-transitive; 1:1 relationship; any account/region; no overlapping CIDR |
| Transit Gateway (TGW) | Hub-and-spoke: connect many VPCs \+ on-prem | Transitive routing; 1 TGW can handle thousands of VPCs; route tables on TGW; share via RAM |
| AWS PrivateLink | Privately access a service or resource without full VPC peering | An interface endpoint can consume an endpoint service backed by an NLB. A resource endpoint can expose eligible resources through a resource gateway. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/privatelink/create-endpoint-service.html), [AWS 3](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-resources.html)) |
| Site-to-Site VPN | Encrypted IPsec tunnels | Standard tunnels support up to 1.25 Gbps per tunnel. Supported large-bandwidth tunnels go up to 5 Gbps per tunnel. ([AWS](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)) |
| Direct Connect (DX) | Private dedicated or hosted connectivity from on-premises to AWS | Dedicated ports include 1/10/100/400 Gbps depending on location. Traffic is unencrypted by default. Supported links can use MACsec. ([AWS 1](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html), [AWS 2](https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html)) |
| Direct Connect \+ VPN | Encrypted tunnel over Direct Connect | Best of both: dedicated bandwidth \+ encryption for compliance |
| VPN CloudHub | Hub-and-spoke VPN for multiple on-premises sites | A virtual private gateway can let supported sites communicate with each other through their VPN connections. ([AWS](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPN_CloudHub.html)) |

| 🧠 MNEMONIC: VPN supplies IPsec encryption. Direct Connect supplies private connectivity. Combine them for IPsec over dedicated connectivity, or consider MACsec for supported link encryption. ([AWS 1](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html), [AWS 2](https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html), [AWS 3](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)) |
| :---- |

## **VPC Flow Logs**

**What it captures:** IP traffic metadata from a VPC, subnet or ENI. Destinations include CloudWatch Logs, S3 and Amazon Data Firehose. AWS excludes such traffic as Amazon-provided DNS, DHCP and supported link-local services. ([AWS 1](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html), [AWS 2](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-limitations.html))


---

[< ElastiCache - Caching Strategies](11-elasticache.md) | [Back to README](../README.md) | [Route 53 - DNS and Routing Policies >](13-route53.md)
