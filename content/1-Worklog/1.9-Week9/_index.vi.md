---
title: "Báo cáo công việc Tuần 9"
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Tìm hiểu cách build image Spring Boot, lưu image trên ECR và cách ECS dùng IAM role cùng Secrets Manager khi khởi chạy task.
- Tìm hiểu cách Fargate, Application Load Balancer và HTTPS phối hợp khi triển khai backend.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc             | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------------------- | ------------ | --------------- | -------------- |
| 1 | **Tìm hiểu cách đóng gói backend và dùng ECR** <br> - Đọc ví dụ build Docker và đẩy image lên ECR. Ghi lại cách dùng Java 21 và Maven để đóng gói Spring Boot, cùng cách dùng tag để nhận diện image trên ECR. | 09/11/2026 | 09/11/2026 | [Amazon ECR](../../5-workshop/5.6-ecr/) |
| 2 | **Tìm hiểu IAM role và secret của backend** <br> - So sánh ECS execution role và task role. Tìm hiểu quyền cần để kéo image, ghi log, đọc secret khi khởi chạy và quyền mà ứng dụng dùng trong lúc chạy. | 10/11/2026 | 10/11/2026 | [IAM và Secrets Manager](../../5-workshop/5.5-iam-secrets/) <br> [Biến môi trường và secret](../../5-workshop/5.8-ecs-fargate/5.8.3-environment-and-secrets/) |
| 3 | **Tìm hiểu chứng chỉ HTTPS cho API** <br> - Tìm hiểu cách yêu cầu chứng chỉ ACM cho tên miền API tại Region của ALB. Ghi lại cách xác thực qua DNS và vị trí chọn chứng chỉ trên HTTPS listener. | 11/11/2026 | 11/11/2026 | [Chứng chỉ ACM cho ALB](../../5-workshop/5.7-alb/5.7.3-acm-certificate/) |
| 4 | **Tìm hiểu cấu hình Fargate task và service** <br> - Xem task definition mẫu để biết nơi khai báo image, cổng, biến môi trường và CloudWatch Logs. Tìm hiểu cách ECS service dùng cấu hình đó để khởi chạy và duy trì task. | 12/11/2026 | 12/11/2026 | [ECS Fargate](../../5-workshop/5.8-ecs-fargate/) <br> [CloudWatch Logs](../../5-workshop/5.13-monitoring-and-security/5.13.1-cloudwatch-logs/) |
| 5 | **Tìm hiểu đường kết nối từ ALB đến ECS task** <br> - Tìm hiểu cách tên miền API trỏ tới ALB và cách HTTPS listener chuyển lưu lượng đến target group loại IP. Ghi lại nơi cấu hình cổng 8080 và đường dẫn kiểm tra tình trạng. | 13/11/2026 | 13/11/2026 | [Target group và health check](../../5-workshop/5.7-alb/5.7.1-target-group-and-health-check/) <br> [HTTPS listener](../../5-workshop/5.7-alb/5.7.4-https-listener/) <br> [Mạng ECS và Load Balancer](../../5-workshop/5.8-ecs-fargate/5.8.5-network-and-load-balancer/) <br> [Bản ghi Route 53](../../5-workshop/5.10-cloudfront-dns/5.10.6-route53-records/) |
| 6 | **Tìm hiểu cách kiểm tra lỗi khởi động backend** <br> - Đọc các bước kiểm tra và ghi lại cách dùng trạng thái target, ECS service events và CloudWatch Logs để xác định nguyên nhân khi backend chưa khởi động được. | 14/11/2026 | 14/11/2026 | [Target group và health check](../../5-workshop/5.7-alb/5.7.1-target-group-and-health-check/) <br> [CloudWatch Logs](../../5-workshop/5.13-monitoring-and-security/5.13.1-cloudwatch-logs/) |

### Kết quả đạt được tuần 9:

- Tóm tắt được các bước từ build image đến chuẩn bị task definition cho Fargate, gồm role, secret và log.
- Xác định được mối liên hệ giữa tên miền API, listener của ALB và target group, cũng như nơi cần xem khi task không qua kiểm tra tình trạng.
