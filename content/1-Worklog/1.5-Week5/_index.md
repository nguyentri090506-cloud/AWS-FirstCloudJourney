---
title: "Week 5 Work Report"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Practise using WAF monitoring, KMS encryption on S3, and SNS/SQS message delivery with sample resources.
- Implement the landing page, the brand and product pages, and the category page in the Bite to Business frontend.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Sources |
| --- | --- | --- | --- | --- |
| 1 | **WAF Web ACL and landing page layout** <br> - **Lab:** Attach a Web ACL with a managed rule group to the sample application and review which rules are configured. <br> - **Frontend:** Build the landing page using the header, hero, and product preview components. | 12/10/2026 | 12/10/2026 | [AWS WAF lab](https://000026.awsfcaj.com/) |
| 2 | **WAF Count mode and landing navigation** <br> - **Lab:** Put a test rule in Count mode, send normal requests to the lab application, and inspect metrics and sampled requests. <br> - **Frontend:** Add the customer segments, calls to action, and navigation from the landing page to the catalog. | 13/10/2026 | 13/10/2026 | [AWS WAF lab](https://000026.awsfcaj.com/) |
| 3 | **KMS encryption and the brand directory** <br> - **Lab:** Create a KMS key, upload a sample S3 object with SSE-KMS, and check the encryption setting on the object. <br> - **Frontend:** Build the brand directory with brand cards, search, and category filters. | 14/10/2026 | 14/10/2026 | [AWS KMS lab](https://000033.awsfcaj.com/) |
| 4 | **KMS permissions and brand product listings** <br> - **Lab:** Compare access to the encrypted object using lab identities with different S3 and KMS permissions. <br> - **Frontend:** Build the brand detail page with a product grid, sorting, and loading states. | 15/10/2026 | 15/10/2026 | [AWS KMS lab](https://000033.awsfcaj.com/) |
| 5 | **SNS subscriptions and the category page** <br> - **Lab:** Subscribe a test SQS queue to an SNS topic, publish a lab message, and confirm it arrives in the queue. <br> - **Frontend:** Build the category sidebar and product results on the category page. | 16/10/2026 | 16/10/2026 | [SNS and SQS lab](https://000077.awsfcaj.com/) |
| 6 | **SNS fan-out and catalog filtering** <br> - **Lab:** Follow the fan-out exercise to compare how subscribed queues receive the same test event. <br> - **Frontend:** Connect category selection to the product filters and check loading, empty, and error states while navigating the catalog. | 17/10/2026 | 17/10/2026 | [SNS and SQS lab](https://000077.awsfcaj.com/) |

### Week 5 Achievements:

- Compared WAF rule matches, checked access to a KMS-encrypted object, and followed a sample message from SNS to SQS.
- Built the landing sections, brand directory and product grid, and category filters in the frontend.
