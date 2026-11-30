---
title: "Week 9 Work Report"
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Learn how a Spring Boot image is built and stored in ECR, and how ECS uses IAM roles and Secrets Manager when it starts a task.
- Study how Fargate, the Application Load Balancer, and HTTPS fit together when deploying a backend.

### Tasks to be carried out this week:

| Day | Task                    | Start Date | Completion Date | Resources |
| --- | ----------------------- | ---------- | --------------- | --------- |
| 1 | **Packaging the backend and using ECR** <br> - Read through the Docker build and ECR examples. Note how Java 21 and Maven produce the Spring Boot image, and how a tag identifies the image in ECR. | 09/11/2026 | 09/11/2026 | [Amazon ECR](../../5-workshop/5.6-ecr/) |
| 2 | **IAM roles and backend secrets** <br> - Compare the ECS execution role and task role. Learn which permissions are used to pull an image, write logs, and read secrets at startup, and which are used by the application while it runs. | 10/11/2026 | 10/11/2026 | [IAM and Secrets Manager](../../5-workshop/5.5-iam-secrets/) <br> [Environment and secrets](../../5-workshop/5.8-ecs-fargate/5.8.3-environment-and-secrets/) |
| 3 | **HTTPS certificate for the API** <br> - Look up how to request an ACM certificate for the API domain in the ALB Region. Note how DNS validation works and where the certificate is selected on the HTTPS listener. | 11/11/2026 | 11/11/2026 | [ACM certificate for ALB](../../5-workshop/5.7-alb/5.7.3-acm-certificate/) |
| 4 | **Fargate task and service settings** <br> - Review a sample task definition to see where the image, port, environment settings, and CloudWatch Logs are declared. Follow how an ECS service uses that definition to start and maintain tasks. | 12/11/2026 | 12/11/2026 | [ECS Fargate](../../5-workshop/5.8-ecs-fargate/) <br> [CloudWatch Logs](../../5-workshop/5.13-monitoring-and-security/5.13.1-cloudwatch-logs/) |
| 5 | **How ALB reaches ECS tasks** <br> - Study how the API domain points to the ALB and how the HTTPS listener forwards traffic to an IP target group. Note where port 8080 and the health-check path are configured. | 13/11/2026 | 13/11/2026 | [Target group and health check](../../5-workshop/5.7-alb/5.7.1-target-group-and-health-check/) <br> [HTTPS listener](../../5-workshop/5.7-alb/5.7.4-https-listener/) <br> [ECS networking and load balancer](../../5-workshop/5.8-ecs-fargate/5.8.5-network-and-load-balancer/) <br> [Route 53 records](../../5-workshop/5.10-cloudfront-dns/5.10.6-route53-records/) |
| 6 | **Diagnosing a backend startup issue** <br> - Read the validation steps and note how target health, ECS service events, and CloudWatch Logs help narrow down a startup issue. | 14/11/2026 | 14/11/2026 | [Target group and health check](../../5-workshop/5.7-alb/5.7.1-target-group-and-health-check/) <br> [CloudWatch Logs](../../5-workshop/5.13-monitoring-and-security/5.13.1-cloudwatch-logs/) |

### Week 9 Achievements:

- Summarized the steps from building the image to preparing the Fargate task definition, including roles, secrets, and logs.
- Identified how the API domain, ALB listener, and target group connect, and where to look if a task fails its health check.
