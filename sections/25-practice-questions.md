# **Exam-Style Practice Questions (But Without MCQs, So Think!)**

The questions are grouped by their primary domain in the current exam guide. Question numbers match the earlier edition. ([AWS](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html))

## **Domain 1: Design Secure Architectures**

### **Q2**

**Question:** A startup stores user-uploaded images in S3. As the company grows, it needs to serve images with low latency to global users while protecting the bucket from direct public access. What is the most appropriate solution?

**Answer:** Configure CloudFront with the S3 bucket as a regular bucket origin. Keep S3 Block Public Access enabled. Attach an origin access control (OAC), configure it to sign requests, and give the `cloudfront.amazonaws.com` service principal `s3:GetObject` through a bucket policy scoped to the distribution's ARN with `AWS:SourceArn`. CloudFront can read the origin without making the bucket public. ([AWS 1](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html), [AWS 2](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html))

### **Q6**

**Question:** A company stores sensitive customer data in S3. It needs to discover PII automatically, encrypt data at rest with a key it controls, detect anomalous S3 access and record object API activity. Which combination meets these requirements?

**Answer:** Enable Amazon Macie automated sensitive data discovery for S3 coverage, and use targeted discovery jobs where comprehensive scans of specified objects are needed. Configure SSE-KMS with a customer managed KMS key. Enable GuardDuty S3 Protection for S3 data-event threat detection and configure CloudTrail S3 data events for the buckets and read/write activity in scope. The default CloudTrail event history covers management events. ([AWS 1](https://docs.aws.amazon.com/macie/latest/user/discovery-asdd.html), [AWS 2](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html), [AWS 3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html), [AWS 4](https://docs.aws.amazon.com/guardduty/latest/ug/s3-protection.html), [AWS 5](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html), [AWS 6](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html))

### **Q7**

**Question:** An EC2 instance in a private subnet calls DynamoDB in the same Region. The company wants to avoid traversing the internet and paying NAT gateway processing charges for those requests. What should the architect configure?

**Answer:** Create a DynamoDB gateway VPC endpoint in the application VPC and associate the private subnet route table with it. AWS adds a route for the DynamoDB service prefix list through that endpoint. Scope endpoint and IAM permissions as needed. Gateway endpoints carry no additional endpoint charge. ([AWS](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html))

## **Domain 2: Design Resilient Architectures**

### **Q1**

**Question:** A company runs an e-commerce application and a MySQL database on one EC2 instance with an attached EBS volume. It needs to recover from a single-AZ outage with an RTO under 5 minutes and an RPO under 1 minute. The application can run statelessly and is compatible with RDS for MySQL. What should a solutions architect recommend?

**Answer:** Move shared application state off local disks, run the application in an EC2 Auto Scaling group with sufficient capacity across at least two AZs behind an ALB, and move the database to an RDS for MySQL Multi-AZ DB instance. RDS synchronously replicates to a standby and typically fails over in 60–120 seconds. Configure ALB health checks and test client reconnects, failover and residual capacity together before claiming the workload meets either target. ([AWS 1](https://docs.aws.amazon.com/autoscaling/ec2/userguide/disaster-recovery-resiliency.html), [AWS 2](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html), [AWS 3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [AWS 4](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html), [AWS 5](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_fault_isolation_multiaz_region_system.html))

## **Domain 3: Design High-Performing Architectures**

### **Q3**

**Question:** A financial application requires atomic writes to items in several DynamoDB tables in the same account and Region. It averages 2,000 transactions per second and can spike abruptly to 10,000. Which approach should the architect choose?

**Answer:** Use `TransactWriteItems` for atomic writes. For items up to 1 KB, each transactional write consumes two write units per item. Multiply by the items written to each table and account for index writes and partition-key distribution. On-demand is an option for the variable traffic. An abrupt 5× increase can throttle if it exceeds warm throughput or table quotas, so review capacity and pre-warm the affected tables and indexes when required. ([AWS 1](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html), [AWS 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html), [AWS 3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html), [AWS 4](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/warm-throughput.html))

### **Q4**

**Question:** A streaming service ingests 1 TB of clickstream data per hour and needs real-time trending metrics as well as a copy of raw events in S3. What architecture meets both requirements?

**Answer:** Ingest events with Kinesis Data Streams. With provisioned capacity and decimal units, 1 TB/hour is about 278 MB/s, so the sustained byte-rate limit alone implies a lower bound of about 278 shards at 1 MB/s per shard. Check records per second (1,000 writes per shard), partition distribution, peaks and reader capacity. Use Managed Service for Apache Flink for stream aggregation and Amazon Data Firehose to deliver raw events to S3. Application code can publish the aggregate results to DynamoDB. ([AWS 1](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html), [AWS 2](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html), [AWS 3](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html), [AWS 4](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html))

### **Q5**

**Question:** Repeated catalog reads overload a web application's database at peak hours. Catalog data changes at most hourly and the application tolerates bounded staleness. Which change should the architect evaluate first?

**Answer:** Use an ElastiCache cache-aside pattern with Valkey or Redis OSS. Load records from RDS on a cache miss. Choose a TTL based on the acceptable staleness and invalidate keys on updates if fresher reads are required. Check the hit rate and residual database load before adding read replicas. The data provided is insufficient to determine the cheapest overall configuration. ([AWS 1](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html), [AWS 2](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html), [AWS 3](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/cache-validity.html), [AWS 4](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html))

## **Domain 4: Design Cost-Optimized Architectures**

### **Q8**

**Question:** A company runs nightly 3–4 hour Spark jobs over log files in S3. A job can be restarted if interrupted. How could the company reduce compute costs?

**Answer:** Evaluate Amazon EMR on EC2 with On-Demand primary and core nodes and Spot task nodes. Use instance fleets with eligible capacity pools and a suitable allocation strategy. Keep input and outputs in S3 and design the job to tolerate retries. Compare total run cost, including interruption and restart overhead, before choosing the configuration. ([AWS 1](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-plan-instances-guidelines.html), [AWS 2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html))

### **Q9**

**Question:** A company retains 100 TB of logs. It accesses them often in the first 30 days, rarely from days 30–90 and almost never after day 90. From day 365 onward, retrieval within a typical 12-hour window is acceptable. Which S3 Lifecycle rules should it consider?

**Answer:** Start with Standard, evaluate Standard-IA from day 30 and Glacier Flexible Retrieval from day 90. Evaluate Deep Archive from day 365 using **Standard retrieval**, which typically completes within 12 hours. Deep Archive Bulk typically takes up to 48 hours. Model monitoring, transitions, billable sizes, minimum storage durations and retrieval charges. For a strict 12-hour deadline, choose and test a retrieval path with margin rather than relying on the typical Deep Archive duration. ([AWS 1](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html), [AWS 2](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html), [AWS 3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html), [AWS 4](https://aws.amazon.com/s3/pricing/))

### **Q10**

**Question:** A three-tier application uses ALB, EC2 and RDS for MySQL. Weekdays have a predictable 8 AM–6 PM peak, with negligible traffic overnight and at weekends. Which purchasing strategy should the company evaluate?

**Answer:** Schedule EC2 Auto Scaling around the known demand profile and retain enough off-peak capacity to meet availability requirements. Compare a Reserved Instance or Savings Plan for persistent usage against On-Demand for the part-time peak based on the actual weekly hours, rates and commitments. For RDS running continuously, compare a matching RDS Reserved Instance with an eligible Database Savings Plan, including term commitments and fees. Different discounts cannot stack on the same database usage. ([AWS 1](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-scheduled-scaling.html), [AWS 2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html), [AWS 3](https://aws.amazon.com/savingsplans/compute-pricing/), [AWS 4](https://aws.amazon.com/rds/reserved-instances/), [AWS 5](https://aws.amazon.com/savingsplans/database-pricing/))

---

[< Most-Confused Services and Concepts](24-common-confusions.md) | [Back to README](../README.md) | [Summary: Service Selection by Problem Type >](26-summary-quick-reference.md)
