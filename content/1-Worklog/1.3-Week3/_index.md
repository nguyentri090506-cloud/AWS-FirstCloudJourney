---
title: "Week 3 Work Report"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Practise inspecting lab resources with AWS CLI and grouping them by tag.
- Work through Secrets Manager and S3 access exercises using sample data.
- Draft the six storefront and order screens in Figma.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **AWS CLI and the landing page wireframe** <br> - **Lab:** Check the active identity and Region, then list the lab’s S3 and EC2 resources using the CLI. <br> - **Figma:** Lay out the landing page header, hero, catalog preview, and entry points to the storefront. | 28/09/2026 | 28/09/2026 | [AWS CLI lab](https://000011.awsfcaj.com/) <br> [Figma design](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 2 | **Tagging resources and designing the brand and product pages** <br> - **Lab:** Tag sample resources and use a tag filter to check what appears in a resource group. <br> - **Figma:** Draft the brand directory and the product grid on the brand detail screen. | 29/09/2026 | 29/09/2026 | [Resource tags lab](https://000027.awsfcaj.com/) <br> [Figma design](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 3 | **Secrets Manager and the category page** <br> - **Lab:** Review the RDS example and identify how a secret stores test database credentials and how a lab identity may read it. <br> - **Figma:** Design the category sidebar, product grid, and controls for filtering the catalog. | 30/09/2026 | 30/09/2026 | [Secrets Manager lab](https://000096.awsfcaj.com/) <br> [Figma design](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 4 | **Using a lab secret in Fargate and drafting the payment page** <br> - **Lab:** Configure the sample task to read a Secrets Manager value and check the resulting task state. <br> - **Figma:** Lay out the payment summary, QR payment area, and pending confirmation state. | 01/10/2026 | 01/10/2026 | [Secrets Manager lab](https://000096.awsfcaj.com/) <br> [Figma design](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 5 | **S3 transport controls and the order status page** <br> - **Lab:** Review the sample bucket policy that requires HTTPS and verify access over HTTPS. <br> - **Figma:** Sketch the order detail, status indicators, and package information. | 02/10/2026 | 02/10/2026 | [S3 security lab](https://000069.awsfcaj.com/) <br> [Figma design](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 6 | **S3 public access and the order history page** <br> - **Lab:** Enable Block Public Access on the lab bucket and compare signed and public access to a sample object. <br> - **Figma:** Design the list of active and past orders, including the empty state and the link to order details. | 03/10/2026 | 03/10/2026 | [S3 security lab](https://000069.awsfcaj.com/) <br> [Figma design](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |

### Week 3 Achievements:

- Used the CLI and tags to identify lab resources, and checked how a Fargate task reads a sample secret.
- Checked HTTPS and public access settings on S3 lab buckets.
- Drafted the landing page, the brand and product pages, the category page, the payment page, and the order status and order history pages in Figma.
