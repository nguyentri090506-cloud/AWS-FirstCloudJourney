---
title: "Week 10 Work Report"
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Study how S3, CloudFront, Route 53, and ACM serve the frontend over HTTPS.
- Learn how CloudFront routes frontend and API requests and how GitHub Actions can publish updates to both components.

### Tasks to be carried out this week:

| Day | Task                    | Start Date | Completion Date | Resources |
| --- | ----------------------- | ---------- | --------------- | --------- |
| 1   | **GitHub Actions access to AWS** <br> - Read how GitHub OIDC lets workflow runs assume IAM roles for frontend and backend deployment. Follow the backend example from the commit-tagged image in ECR to an ECS service update. | 16/11/2026 | 16/11/2026      | [GitHub OIDC and IAM roles](../../5-workshop/5.14-cicd/5.14.1-github-oidc/) <br> [GitHub Actions CI/CD](../../5-workshop/5.14-cicd/) |
| 2   | **Private S3 origin for CloudFront** <br> - Look up how a Vite build is uploaded to a private S3 bucket and how CloudFront uses Origin Access Control to read it. Note where the default page is selected. | 17/11/2026 | 17/11/2026      | [S3 frontend](../../5-workshop/5.9-s3-frontend/) <br> [Origins and OAC](../../5-workshop/5.10-cloudfront-dns/5.10.2-origins-and-oac/) |
| 3   | **Domain records and HTTPS certificates** <br> - Review how Route 53 aliases point the website and API names to their destinations. Note why the CloudFront certificate is requested in us-east-1 while the ALB certificate is issued in the ALB Region. | 18/11/2026 | 18/11/2026      | [ACM certificate for CloudFront](../../5-workshop/5.10-cloudfront-dns/5.10.1-acm-certificate-for-cloudfront/) <br> [Route 53 records](../../5-workshop/5.10-cloudfront-dns/5.10.6-route53-records/) |
| 4   | **Frontend and API paths in CloudFront** <br> - Compare how CloudFront handles static pages and API requests. Read how a rewrite lets users refresh a frontend page and why the API behavior forwards requests to the ALB with caching disabled. | 19/11/2026 | 19/11/2026      | [API behavior](../../5-workshop/5.10-cloudfront-dns/5.10.4-api-behavior/) <br> [SPA rewrite function](../../5-workshop/5.10-cloudfront-dns/5.10.5-spa-rewrite-function/) |
| 5   | **Frontend release workflow** <br> - Walk through the GitHub Actions example to see how it builds the frontend, syncs files to S3, and requests a CloudFront invalidation. Note where to review the result of each step. | 20/11/2026 | 20/11/2026      | [Frontend build and S3 upload](../../5-workshop/5.14-cicd/5.14.4-frontend-build-and-s3/) <br> [CloudFront invalidation](../../5-workshop/5.14-cicd/5.14.5-cloudfront-invalidation/) |
| 6   | **What to check after a release** <br> - Read the validation checklist for the landing page, direct links to storefront pages, and the API health endpoint. Note how to trace a failed check back to CloudFront or ECS. | 21/11/2026 | 21/11/2026 | [CloudFront distribution validation](../../5-workshop/5.10-cloudfront-dns/5.10.7-distribution-validation/) <br> [ECS deployment](../../5-workshop/5.14-cicd/5.14.3-ecs-deployment/) |

### Week 10 Achievements:

- Outlined how the domain maps to CloudFront, how CloudFront reads from private S3, and how API requests reach the ALB.
- Identified the stages in each GitHub Actions workflow and noted what to check after a release.
