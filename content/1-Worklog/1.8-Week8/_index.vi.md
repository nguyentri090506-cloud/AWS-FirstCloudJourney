---
title: "Báo cáo công việc Tuần 8"
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

- Chuẩn bị VPC và các quy tắc lưu lượng cho ALB và ECS service của dự án.
- Chuẩn bị DNS và cấu hình backend cần cho lần triển khai đầu.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc                     | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ----------------------------- | ------------ | --------------- | -------------- |
| 1 | **Lên dải địa chỉ cho VPC dự án** <br> - Lên cấu hình VPC tại Singapore trải trên hai Availability Zone. Chia CIDR riêng cho public subnet và private subnet rồi ghi rõ mục đích sử dụng. | 02/11/2026 | 02/11/2026 | [VPC dự án](../../5-workshop/5.4-vpc/) |
| 2 | **Tạo subnet và cấu hình route public** <br> - Tạo hai public subnet và hai private subnet. Gắn Internet Gateway và liên kết public route table với các public subnet dành cho ALB và ECS service. | 03/11/2026 | 03/11/2026 | [VPC dự án](../../5-workshop/5.4-vpc/) <br> [Internet Gateway và route](../../5-workshop/5.4-vpc/5.4.3-internet-gateway-and-routes/) |
| 3 | **Chuẩn bị DNS và vị trí cấp chứng chỉ** <br> - Chuẩn bị public hosted zone trong Route 53 và xác định các bản ghi cho frontend và API. Ghi Region cấp chứng chỉ ACM cho hai đầu: Singapore cho ALB và `us-east-1` cho CloudFront. | 04/11/2026 | 04/11/2026 | [Bản ghi Route 53](../../5-workshop/5.10-cloudfront-dns/5.10.6-route53-records/) <br> [Chứng chỉ ACM cho CloudFront](../../5-workshop/5.10-cloudfront-dns/5.10.1-acm-certificate-for-cloudfront/) |
| 4 | **Gắn S3 Gateway Endpoint** <br> - Gắn S3 Gateway Endpoint vào hai route table private. Kiểm tra các route tới S3 và liên kết subnet trong VPC của dự án. | 05/11/2026 | 05/11/2026 | [S3 Gateway Endpoint](../../5-workshop/5.4-vpc/5.4.5-s3-gateway-endpoint/) |
| 5 | **Chuẩn bị cấu hình runtime của backend** <br> - Liệt kê cấu hình backend cần cho database và dịch vụ tích hợp. Xác định giá trị nào nạp từ Secrets Manager và giá trị nào khai báo bằng biến môi trường ECS. | 06/11/2026 | 06/11/2026 | [IAM và Secrets Manager](../../5-workshop/5.5-iam-secrets/) <br> [Biến môi trường và secret](../../5-workshop/5.8-ecs-fargate/5.8.3-environment-and-secrets/) |
| 6 | **Tách lưu lượng của Load Balancer và ECS task** <br> - Chuẩn bị hai security group riêng. Cho phép HTTPS vào ALB và TCP 8080 vào ECS task từ security group của ALB. Đối chiếu đường kết nối với target group dự kiến. | 07/11/2026 | 07/11/2026 | [Security group](../../5-workshop/5.4-vpc/5.4.4-security-groups/) <br> [Target group và health check](../../5-workshop/5.7-alb/5.7.1-target-group-and-health-check/) |

### Kết quả đạt được tuần 8:

- Thiết lập VPC trên hai Availability Zone, cấu hình route, gắn S3 Gateway Endpoint vào các route table private đã chọn và tách security group cho ALB và task.
- Ghi lại phương án DNS và xác định thông tin backend cần lưu trong Secrets Manager hoặc khai báo trong task definition.
