# **Application Integration & Orchestration**

| Service | Purpose | Key Facts |
| ----- | ----- | ----- |
| AWS Step Functions | Serverless workflow orchestration | Standard runs up to one year. Express runs up to five minutes, with synchronous and asynchronous options that differ in execution semantics. ([AWS](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)) |
| Amazon AppFlow | Managed SaaS data transfers | Flow triggers and available encryption or connectivity options depend on the connector and configuration. ([AWS](https://docs.aws.amazon.com/appflow/latest/userguide/what-is-appflow.html)) |
| Amazon API Gateway | REST, HTTP and WebSocket APIs | REST and HTTP have different feature sets. REST supports API keys, usage plans, response caching and WAF. HTTP supports native JWT authorizers. ([AWS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)) |
| AWS AppSync | Managed GraphQL and Events APIs | GraphQL supports WebSocket subscriptions and data sources such as DynamoDB and Lambda. The Events API provides managed real-time pub/sub. ([AWS 1](https://docs.aws.amazon.com/appsync/latest/devguide/what-is-appsync.html), [AWS 2](https://docs.aws.amazon.com/appsync/latest/eventapi/event-api-welcome.html)) |
| Amazon Simple Workflow Service (SWF) | Managed task coordination with workers and deciders | Step Functions is an option for new serverless workflows, including callback patterns for external approvals. ([AWS 1](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-welcome.html), [AWS 2](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)) |

For custom domain setup, see [Route 53 and API Gateway](13-route53.md#custom-domain-for-api-gateway). ([AWS 1](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-regional-api-custom-domain-create.html), [AWS 2](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-api-gateway.html))

---

[< Analytics Services](21-analytics.md) | [Back to README](../README.md) | [Other Important Services >](23-other-services.md)
