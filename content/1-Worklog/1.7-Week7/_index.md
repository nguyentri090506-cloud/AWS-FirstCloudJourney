---
title: "Week 7 Work Report"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- Begin applying AWS services to Bite to Business by mapping the storefront and Java API to their deployment components.
- Set up the team’s AWS access and budget and prepare the frontend build and domain for deployment.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Mapping the Bite to Business architecture** <br> - Map browser requests to CloudFront and the static frontend build in S3. Map API requests to an Application Load Balancer and a Java container on ECS Fargate. <br> - Record ECR as the image registry and identify where the backend will need runtime permissions and configuration. | 26/10/2026 | 26/10/2026 | [Project architecture](../../5-workshop/5.1-overview/5.1.1-project-architecture/) |
| 2 | **AWS account access for the team** <br> - Set up IAM access and MFA for the project. Check the active CLI identity and the Singapore Region before provisioning resources. | 27/10/2026 | 27/10/2026 | [IAM access and MFA](../../5-workshop/5.2-prerequisites/5.2.2-iam-access-and-mfa/) |
| 3 | **Monthly budget alert** <br> - Create a monthly AWS Budgets cost budget for the project account. Review its thresholds and the email address receiving alerts. | 28/10/2026 | 28/10/2026 | [Budget and costs](../../5-workshop/5.2-prerequisites/5.2.3-budget-and-costs/) |
| 4 | **Preparing the frontend build for S3** <br> - Prepare the Vite build and review `dist/`, including `index.html` and its assets. Use this layout to plan the private S3 origin and CloudFront delivery. | 29/10/2026 | 29/10/2026 | [Source code and tools](../../5-workshop/5.2-prerequisites/5.2.4-source-code-and-tools/) <br> [S3 frontend](../../5-workshop/5.9-s3-frontend/) |
| 5 | **Project domain and payment callback** <br> - Record the registered domain and the names needed for the storefront and the API. Identify the SePay callback that will need an HTTPS endpoint when DNS is ready. | 30/10/2026 | 30/10/2026 | [Domain registrar](../../5-workshop/5.3-external-services/5.3.5-domain-registrar/) <br> [SePay configuration](../../5-workshop/5.3-external-services/5.3.4-sepay/) |
| 6 | **Identifying deployment and runtime permissions** <br> - List the permissions needed to publish the frontend to S3, release a backend image, and start an ECS task. Separate deployment access from permissions granted to application code. | 31/10/2026 | 31/10/2026 | [Services and data flow](../../5-workshop/5.1-overview/5.1.2-services-and-data-flow/) <br> [IAM and Secrets Manager](../../5-workshop/5.5-iam-secrets/) |

### Week 7 Achievements:

- Mapped the storefront to S3 and CloudFront, and the Java API to ECR, ECS Fargate, and an Application Load Balancer.
- Prepared the team’s AWS access, configured a monthly cost budget, and documented the frontend build and domain requirements.
