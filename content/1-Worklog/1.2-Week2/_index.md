---
title: "Week 2 Work Report"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Practise hosting a static site with S3 and CloudFront, connecting to RDS, and deploying WordPress on Lightsail.
- Observe how an EC2 Auto Scaling group registers targets with a load balancer, and practise viewing logs and configuring alarms in CloudWatch.
- Set up Route 53 Resolver endpoints and forwarding rules, then test DNS resolution between the lab networks.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Static website with Amazon S3 and CloudFront** <br> - Upload the lab’s static website files to S3 and review the bucket’s access settings. <br> - Configure a CloudFront distribution with the S3 bucket as its origin, then use the distribution URL to verify that the website loads. | 21/09/2026 | 22/09/2026 | [S3 static website lab](https://000057.awsfcaj.com/) <br> [CloudFront with S3 lab](https://000094.awsfcaj.com/) |
| 2 | **Amazon RDS connectivity and recovery** <br> - Follow the RDS lab to prepare the database subnet group and security group, then check how a sample application on EC2 connects to the database endpoint. <br> - Check the backup status, restore a snapshot to a separate DB instance, and verify that it has its own endpoint. | 23/09/2026 | 23/09/2026 | [Amazon RDS lab](https://000005.awsfcaj.com/) |
| 3 | **Deploying a website with Amazon Lightsail** <br> - Follow the Lightsail WordPress exercise and review instance setup and static IP assignment. <br> - Review how a snapshot can be used to move the test site to a larger instance, and identify the resources to remove at the end of the lab. | 24/09/2026 | 24/09/2026 | [Amazon Lightsail lab](https://000045.awsfcaj.com/) |
| 4 | **Application Load Balancer and EC2 Auto Scaling** <br> - Set up a launch template, a target group with health checks, and an Application Load Balancer for the EC2 Auto Scaling lab. <br> - Change the group’s desired capacity and observe when the new EC2 instances register and pass their health checks. | 25/09/2026 | 25/09/2026 | [EC2 Auto Scaling lab](https://000006.awsfcaj.com/) |
| 5 | **Metrics, logs, and alarms with CloudWatch** <br> - Find a log stream and filter its events with a basic CloudWatch Logs Insights query. <br> - Select a CloudWatch metric, set a threshold in a lab alarm, and check the alarm state in the console. | 26/09/2026 | 26/09/2026 | [Amazon CloudWatch lab](https://000008.awsfcaj.com/) |
| 6 | **Hybrid DNS with Route 53 Resolver** <br> - Set up inbound and outbound Resolver endpoints and associate a forwarding rule with the lab VPC. <br> - Run DNS lookups from the lab networks and check which requests use the inbound endpoint and which use the outbound endpoint. | 27/09/2026 | 27/09/2026 | [Hybrid DNS lab](https://000010.awsfcaj.com/) |

### Week 2 Achievements:

- Checked the static website through CloudFront, practised connecting to and restoring an RDS database, and reviewed the Lightsail snapshot workflow.
- Observed target registration and health checks during EC2 scaling, queried CloudWatch logs, and checked the state of a metric alarm.
- Traced DNS queries between the lab networks using the Route 53 Resolver endpoints and forwarding rule.
