---
title: "Week 4 Work Report"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Practise private S3 access, collect VPC Flow Logs, and check a sample site through CloudFront.
- Refine the Figma designs in the first three days and link the browsing, payment, and order flows.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **S3 gateway endpoint and storefront design review** <br> - **Lab:** Add an S3 gateway endpoint to the lab VPC and inspect the route table entry for the S3 prefix list. <br> - **Figma:** Refine the landing page, the brand and product pages, and the category page and reuse consistent product-card and filter components. | 05/10/2026 | 05/10/2026 | [S3 gateway endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) <br> [Figma design](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 2 | **Restricting S3 access and refining the payment page** <br> - **Lab:** Limit the sample bucket to requests from the lab endpoint and test access using the intended IAM identity. <br> - **Figma:** Refine the review and QR payment screens, including waiting for confirmation and returning to order details. | 06/10/2026 | 06/10/2026 | [S3 security lab](https://000069.awsfcaj.com/) <br> [S3 gateway endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) <br> [Figma design](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 3 | **VPC Flow Logs and order screens** <br> - **Lab:** Enable Flow Logs in the lab VPC and generate sample traffic to produce records. <br> - **Figma:** Finish the order status and order history pages, then link the order list, detail, and payment states in the prototype. | 07/10/2026 | 07/10/2026 | [VPC Flow Logs lab](https://000074.awsfcaj.com/) <br> [Figma design](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 4 | **Reading VPC Flow Logs** <br> - **Lab:** Match the source, destination, and port fields to the test traffic. Compare records marked `ACCEPT` and `REJECT`. | 08/10/2026 | 08/10/2026 | [VPC Flow Logs lab](https://000074.awsfcaj.com/) |
| 5 | **Creating a CloudFront distribution** <br> - **Lab:** Use an S3 bucket as the origin for a sample website and check that the CloudFront distribution serves `index.html`. | 09/10/2026 | 09/10/2026 | [CloudFront with S3 lab](https://000094.awsfcaj.com/) |
| 6 | **Checking and cleaning up the CloudFront lab** <br> - **Lab:** Verify that the distribution serves both the test page and its assets, then follow the lab cleanup steps for CloudFront and S3. | 10/10/2026 | 10/10/2026 | [CloudFront with S3 lab](https://000094.awsfcaj.com/) |

### Week 4 Achievements:

- Checked the S3 endpoint route, located traffic records in Flow Logs, and tested a CloudFront distribution against a sample S3 origin.
- Finished the six Figma screens and reviewed navigation between them before starting frontend implementation.
