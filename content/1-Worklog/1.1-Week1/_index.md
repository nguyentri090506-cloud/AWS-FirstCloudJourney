---
title: "Week 1 Work Report"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

- Practise securing an AWS account, setting up a cost budget, and testing IAM access.
- Create the lab VPC and subnets, then launch an EC2 instance and check its network access and storage.
- Test S3 access from EC2 using an IAM role, and verify the active identity and Region in CloudShell.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **AWS account setup and budget alerts** <br> - Review Regions and Availability Zones, set up MFA for the lab account, and locate Billing and Support in the console. <br> - Create a monthly cost budget in AWS Budgets and check the email recipient and alert threshold. | 14/09/2026 | 15/09/2026 | [AWS account setup](https://000001.awsfcaj.com/) <br> [AWS Budgets lab](https://000007.awsfcaj.com/) <br> [AWS Support](https://000009.awsfcaj.com/) |
| 2 | **Access management with IAM** <br> - Create an IAM group and a test user, attach a policy, and check which actions the user can perform. <br> - Assume a lab role and compare the permissions available before and after switching roles. | 15/09/2026 | 16/09/2026 | [IAM lab](https://000002.awsfcaj.com/) |
| 3 | **VPC, subnets, and routing** <br> - Create a VPC with public and private subnets, attach an internet gateway, and associate the appropriate route table with each subnet. <br> - Check how route table entries and security group rules affect connectivity for the lab instances. | 16/09/2026 | 17/09/2026 | [Amazon VPC lab](https://000003.awsfcaj.com/) |
| 4 | **Launching and checking an EC2 instance** <br> - Choose an Amazon Linux AMI and instance type, launch an EC2 instance, and verify that you can connect to it. <br> - Identify the attached EBS volume and practise creating a snapshot. | 17/09/2026 | 18/09/2026 | [Amazon EC2 lab](https://000004.awsfcaj.com/) |
| 5 | **Accessing S3 from EC2 with an IAM role** <br> - Create an IAM role with access to the lab S3 bucket and attach it to the test instance through an instance profile. <br> - Use the AWS CLI on the instance to verify its identity and list objects in the bucket. | 18/09/2026 | 19/09/2026 | [IAM roles for EC2 lab](https://000048.awsfcaj.com/) |
| 6 | **AWS CloudShell and CLI checks** <br> - Open CloudShell in the Region used for the lab and run `aws sts get-caller-identity` to check the account and identity before using the CLI. <br> - Practise creating and inspecting a local test file, and use a read-only AWS CLI command to get familiar with checking its output and permissions. | 19/09/2026 | 20/09/2026 | [AWS CloudShell tutorial](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html) |

### Week 1 Achievements:

- Practised configuring MFA and a budget alert, and compared the permissions of a test user and an assumed role.
- Set up the lab network, checked EC2 connectivity, and practised creating an EBS snapshot.
- Verified identity and S3 access from EC2 and checked the active identity and Region in CloudShell.
