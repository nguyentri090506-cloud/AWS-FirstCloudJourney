---
title: "Week 6 Work Report"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Package a sample application, push its image to ECR, and examine how ECS Fargate runs and updates it.
- Implement the customer payment flow and the order status and order history pages.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **Building a container and starting checkout** <br> - **Lab:** Build the sample image locally, start the container, and check the mapped port and application response. <br> - **Frontend:** Build the checkout steps, cart item list, and package form on the cart page. | 19/10/2026 | 19/10/2026 | [Docker lab](https://000015.awsfcaj.com/) |
| 2 | **Publishing a sample image and preparing payment** <br> - **Lab:** Tag the sample image, push it to the lab ECR repository, and check the image tag in the registry. <br> - **Frontend:** Build quote review and the transition from checkout to the order’s QR payment view. | 20/10/2026 | 20/10/2026 | [Docker and AWS Fargate lab](https://000067.awsfcaj.com/) |
| 3 | **Fargate task definition and payment status** <br> - **Lab:** Review the sample task definition’s image, port, resource allocation, and execution role, then use it to run the lab service. <br> - **Frontend:** Implement pending payment, refresh after successful confirmation, and handle unavailable payment details. | 21/10/2026 | 21/10/2026 | [Docker and AWS Fargate lab](https://000067.awsfcaj.com/) |
| 4 | **ECS load balancing and the order status page** <br> - **Lab:** Inspect the lab service’s target group and check that the sample request reaches a healthy task. <br> - **Frontend:** Implement the order and payment badges and the package list on the order status page. | 22/10/2026 | 22/10/2026 | [Docker and AWS Fargate lab](https://000067.awsfcaj.com/) |
| 5 | **ECS task revisions and the order history page** <br> - **Lab:** Compare task revisions and follow service events while replacing a task in the sample deployment. <br> - **Frontend:** Implement the active and past order views on the order history page, with pagination and links to order details. | 23/10/2026 | 23/10/2026 | [Update an ECS service](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/update-service-parameters.html) |
| 6 | **Checking lab logs and testing order navigation** <br> - **Lab:** Identify the log stream for the sample ECS task and compare container logs with service events to check startup. <br> - **Frontend:** Review navigation from the order list to status and payment, and check the loading and empty views in the browser. | 24/10/2026 | 24/10/2026 | [ECS logs in CloudWatch](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html) |

### Week 6 Achievements:

- Followed the sample container from local build through ECR and ECS Fargate, and checked task health after a revision change.
- Implemented the checkout and QR payment views, order and package status, and the active and past order lists.
