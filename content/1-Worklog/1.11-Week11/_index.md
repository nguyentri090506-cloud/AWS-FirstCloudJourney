---
title: "Week 11 Work Report"
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Learn how to monitor the backend and browser with CloudWatch, SNS, and RUM, and how to read an ECS scaling policy.
- Study how the project’s Bedrock, WAF, and notification services are set up and what to check when validating them.

### Tasks to be carried out this week:

| Day | Task                                                   | Start Date | Completion Date | Resources |
| --- | ------------------------------------------------------ | ---------- | --------------- | --------- |
| 1 | **CloudWatch logs and SNS notifications** <br> - Review where ECS logs are stored and how log retention is set. Look up how CPU and 5xx metrics become CloudWatch alarms and how SNS sends the resulting email alerts. | 23/11/2026 | 23/11/2026 | [CloudWatch Logs](../../5-workshop/5.13-monitoring-and-security/5.13.1-cloudwatch-logs/) <br> [Metrics and alarms](../../5-workshop/5.13-monitoring-and-security/5.13.2-metrics-and-alarms/) |
| 2 | **ECS scaling policy** <br> - Read the Fargate sizing and service scaling examples. Note what the one-to-three-task range and the 60% CPU target control in the example configuration. | 24/11/2026 | 24/11/2026 | [ECS Service Auto Scaling](../../5-workshop/5.8-ecs-fargate/5.8.6-auto-scaling/) |
| 3 | **Bedrock setup for the shopping assistant** <br> - Study the Nova Pro inference profile, ECS task permissions, and Guardrail settings. Note what to check in the backend configuration and logs when validating the AI endpoint in production. | 25/11/2026 | 25/11/2026 | [Amazon Bedrock](../../5-workshop/5.12-bedrock/) <br> [AI validation](../../5-workshop/5.12-bedrock/5.12.5-ai-validation/) |
| 4 | **Browser telemetry and load-balancer logs** <br> - Review how CloudWatch RUM uses a Cognito identity pool to collect browser data and where incoming events can be checked. Read how ALB access logs reach S3 and can be queried with Athena. | 26/11/2026 | 26/11/2026 | [CloudWatch RUM and Cognito](../../5-workshop/5.13-monitoring-and-security/5.13.3-rum-and-identity-pool/) <br> [ALB logs in Athena](../../5-workshop/5.13-monitoring-and-security/5.13.5-glue-and-athena/) |
| 5 | **AWS WAF rules and Count mode** <br> - Compare the WAF configurations for CloudFront and the ALB. Read how Count mode and sampled requests help evaluate which traffic matches a rate rule. | 27/11/2026 | 27/11/2026 | [WAF for CloudFront](../../5-workshop/5.13-monitoring-and-security/5.13.6-waf-cloudfront/) <br> [WAF for ALB](../../5-workshop/5.13-monitoring-and-security/5.13.7-waf-alb/) |
| 6 | **Event delivery and customer notifications** <br> - Read how EventBridge sends order, payment, and package events to SQS, how Lambda processes them, and how SES sends the notification email. Note where failed messages go. | 28/11/2026 | 28/11/2026 | [Email and events](../../5-workshop/5.11-email-and-events/) <br> [SePay configuration](../../5-workshop/5.3-external-services/5.3.4-sepay/) |

### Week 11 Achievements:

- Summarized the settings for CloudWatch alarms, SNS email notifications, ECS scaling, and browser telemetry.
- Recorded how Bedrock access, WAF rules, and event notifications are connected, including checks for RUM data and the production AI endpoint.
