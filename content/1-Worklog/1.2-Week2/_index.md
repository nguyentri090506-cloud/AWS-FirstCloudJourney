---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Check that the sample static site loads through CloudFront and review the WordPress setup in Lightsail.
- Use the database endpoints and load balancer health checks to verify the RDS restore and see when new EC2 instances can receive traffic.
- Read log events and alarm states in CloudWatch, then check how DNS queries travel between the lab networks.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Checking the site at the CloudFront URL** <br> - Put the sample site files in the S3 bucket and review the bucket's access settings. <br> - Point the CloudFront distribution to the bucket, then open the distribution URL to confirm the page loads. | 21/09/2026 | 22/09/2026 | [S3 static website lab](https://000057.awsfcaj.com/) <br> [CloudFront with S3 lab](https://000094.awsfcaj.com/) |
| 2 | **Finding the endpoint of a restored RDS instance** <br> - Prepare the DB subnet group and security group for the lab, then check the endpoint the sample EC2 application uses. <br> - Check the backup status, restore a snapshot to a separate DB instance, and compare its endpoint with the original one. | 23/09/2026 | 23/09/2026 | [Amazon RDS lab](https://000005.awsfcaj.com/) |
| 3 | **Reviewing the WordPress instance in Lightsail** <br> - Work through the lab steps for creating a WordPress instance and attaching a static IP address. <br> - Review how a snapshot can move the test site to a larger instance, then note what to clean up after the exercise. | 24/09/2026 | 24/09/2026 | [Amazon Lightsail lab](https://000045.awsfcaj.com/) |
| 4 | **Checking when new EC2 instances can receive traffic** <br> - Set up the launch template, target group, and Application Load Balancer used in the lab. <br> - Change the Auto Scaling group's desired capacity and watch the new instances register with the target group and pass their health checks. | 25/09/2026 | 25/09/2026 | [EC2 Auto Scaling lab](https://000006.awsfcaj.com/) |
| 5 | **Reading CloudWatch events and checking an alarm** <br> - Open a log stream and use a simple Logs Insights query to narrow the events shown. <br> - Choose a metric for the lab alarm, set its threshold, and read the resulting state in the console. | 26/09/2026 | 26/09/2026 | [Amazon CloudWatch lab](https://000008.awsfcaj.com/) |
| 6 | **Following DNS queries between the lab networks** <br> - Create the inbound and outbound endpoints in Route 53 Resolver and associate the forwarding rule with the lab VPC. <br> - Run DNS lookups from the test networks and identify which requests enter through the inbound endpoint and which are forwarded through the outbound endpoint. | 27/09/2026 | 27/09/2026 | [Hybrid DNS lab](https://000010.awsfcaj.com/) |

### Week 2 Achievements:

- Opened the sample site through the CloudFront URL and identified where Lightsail uses a static IP and a snapshot in the WordPress lab.
- Confirmed that the RDS restore created a separate endpoint, and observed when newly registered EC2 targets passed their health checks.
- Filtered log events, checked a CloudWatch alarm's state, and identified the direction each DNS lookup took through Route 53 Resolver.
