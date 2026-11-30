---
title: "Week 8 Work Report"
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

- Prepare the project VPC and traffic controls for the ALB and ECS service.
- Prepare the DNS and backend configuration needed before the first deployment.

### Tasks to be carried out this week:

| Day | Task                               | Start Date | Completion Date | Resources |
| --- | ---------------------------------- | ---------- | --------------- | --------- |
| 1 | **Project VPC addressing** <br> - Plan a VPC in Singapore spanning two Availability Zones. Allocate separate CIDR ranges for the public and private subnets and record their intended use. | 02/11/2026 | 02/11/2026 | [Project VPC](../../5-workshop/5.4-vpc/) |
| 2 | **Creating subnets and public routes** <br> - Create two public and two private subnets. Attach the internet gateway and associate the public route table with the public subnets reserved for the ALB and the ECS service. | 03/11/2026 | 03/11/2026 | [Project VPC](../../5-workshop/5.4-vpc/) <br> [Internet gateway and routes](../../5-workshop/5.4-vpc/5.4.3-internet-gateway-and-routes/) |
| 3 | **Planning DNS and certificate placement** <br> - Prepare the public hosted zone in Route 53 and identify the frontend and API records. Note the ACM Regions for the two endpoints: Singapore for the ALB and `us-east-1` for CloudFront. | 04/11/2026 | 04/11/2026 | [Route 53 records](../../5-workshop/5.10-cloudfront-dns/5.10.6-route53-records/) <br> [ACM certificate for CloudFront](../../5-workshop/5.10-cloudfront-dns/5.10.1-acm-certificate-for-cloudfront/) |
| 4 | **Attaching the S3 gateway endpoint** <br> - Associate the S3 gateway endpoint with the two private route tables. Review the routes added for S3 and the subnet associations in the project VPC. | 05/11/2026 | 05/11/2026 | [S3 gateway endpoint](../../5-workshop/5.4-vpc/5.4.5-s3-gateway-endpoint/) |
| 5 | **Preparing backend runtime settings** <br> - Inventory backend settings for database and service integrations. Identify which values will be injected from Secrets Manager and which settings can be supplied as ECS environment variables. | 06/11/2026 | 06/11/2026 | [IAM and Secrets Manager](../../5-workshop/5.5-iam-secrets/) <br> [Environment and secrets](../../5-workshop/5.8-ecs-fargate/5.8.3-environment-and-secrets/) |
| 6 | **Separating load-balancer and task traffic** <br> - Prepare separate security groups. Allow HTTPS on the ALB and TCP 8080 on the ECS task from the ALB security group. Check the path against the planned target group. | 07/11/2026 | 07/11/2026 | [Security groups](../../5-workshop/5.4-vpc/5.4.4-security-groups/) <br> [Target group and health check](../../5-workshop/5.7-alb/5.7.1-target-group-and-health-check/) |

### Week 8 Achievements:

- Set up the VPC across two Availability Zones, with routing, an S3 gateway endpoint on the selected private route tables, and separate security groups for the ALB and tasks.
- Documented the DNS plan and identified which backend settings belong in Secrets Manager and which belong in the task definition.
