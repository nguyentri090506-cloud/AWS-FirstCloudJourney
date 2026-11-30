---
title: "Báo cáo công việc Tuần 11"
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Tìm hiểu cách giám sát backend và trình duyệt bằng CloudWatch, SNS và RUM, đồng thời đọc cấu hình co giãn ECS.
- Tìm hiểu cách thiết lập Bedrock, WAF và các dịch vụ thông báo của dự án, cùng những điểm cần xem khi kiểm tra cấu hình.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc                                              | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ------------------------------------------------------ | ------------ | --------------- | -------------- |
| 1 | **Tìm hiểu log CloudWatch và thông báo SNS** <br> - Tìm hiểu nơi lưu log ECS và cách đặt thời gian lưu log. Đọc cách dùng chỉ số CPU và lỗi 5xx để tạo alarm CloudWatch, rồi chuyển cảnh báo qua email bằng SNS. | 23/11/2026 | 23/11/2026 | [CloudWatch Logs](../../5-workshop/5.13-monitoring-and-security/5.13.1-cloudwatch-logs/) <br> [Chỉ số và alarm](../../5-workshop/5.13-monitoring-and-security/5.13.2-metrics-and-alarms/) |
| 2 | **Tìm hiểu chính sách co giãn ECS** <br> - Đọc ví dụ cấu hình tài nguyên Fargate và co giãn service. Ghi lại ý nghĩa của giới hạn từ một đến ba task và ngưỡng mục tiêu CPU 60% trong cấu hình mẫu. | 24/11/2026 | 24/11/2026 | [ECS Service Auto Scaling](../../5-workshop/5.8-ecs-fargate/5.8.6-auto-scaling/) |
| 3 | **Tìm hiểu cấu hình Bedrock cho trợ lý mua hàng** <br> - Tìm hiểu inference profile Nova Pro, quyền của ECS task và cấu hình Guardrail. Ghi lại những mục cần xem trong cấu hình backend và log khi kiểm tra endpoint AI trên production. | 25/11/2026 | 25/11/2026 | [Amazon Bedrock](../../5-workshop/5.12-bedrock/) <br> [Kiểm tra trợ lý AI](../../5-workshop/5.12-bedrock/5.12.5-ai-validation/) |
| 4 | **Tìm hiểu dữ liệu trình duyệt và log cân bằng tải** <br> - Tìm hiểu cách CloudWatch RUM dùng Cognito identity pool để thu thập dữ liệu trình duyệt và nơi xem sự kiện gửi về. Đọc cách đưa access log của ALB lên S3 để truy vấn bằng Athena. | 26/11/2026 | 26/11/2026 | [CloudWatch RUM và Cognito](../../5-workshop/5.13-monitoring-and-security/5.13.3-rum-and-identity-pool/) <br> [Truy vấn log ALB bằng Athena](../../5-workshop/5.13-monitoring-and-security/5.13.5-glue-and-athena/) |
| 5 | **Tìm hiểu rule AWS WAF và chế độ Count** <br> - So sánh cấu hình WAF cho CloudFront và ALB. Tìm hiểu cách dùng chế độ Count và request mẫu để xem loại lưu lượng nào khớp rule giới hạn. | 27/11/2026 | 27/11/2026 | [WAF cho CloudFront](../../5-workshop/5.13-monitoring-and-security/5.13.6-waf-cloudfront/) <br> [WAF cho ALB](../../5-workshop/5.13-monitoring-and-security/5.13.7-waf-alb/) |
| 6 | **Tìm hiểu sự kiện và thông báo khách hàng** <br> - Tìm hiểu cách EventBridge gửi sự kiện đơn hàng, thanh toán và kiện hàng đến SQS, cách Lambda xử lý và cách SES gửi email thông báo. Ghi lại nơi lưu các thông điệp xử lý lỗi. | 28/11/2026 | 28/11/2026 | [Email và sự kiện](../../5-workshop/5.11-email-and-events/) <br> [Cấu hình SePay](../../5-workshop/5.3-external-services/5.3.4-sepay/) |

### Kết quả đạt được tuần 11:

- Tóm tắt được cấu hình cảnh báo CloudWatch, email SNS, co giãn ECS và thu thập dữ liệu trình duyệt.
- Ghi lại cách kết nối quyền Bedrock, rule WAF và luồng thông báo, kèm các bước cần kiểm tra dữ liệu RUM và endpoint AI trên production.
