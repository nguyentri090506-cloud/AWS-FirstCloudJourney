---
title: "Báo cáo công việc Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Bắt đầu áp dụng dịch vụ AWS cho Bite to Business bằng cách xác định các thành phần triển khai giao diện và Java API.
- Thiết lập quyền AWS và cảnh báo chi phí cho nhóm, đồng thời chuẩn bị bản build frontend và tên miền để triển khai.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Xác định kiến trúc Bite to Business** <br> - Xác định luồng trình duyệt qua CloudFront tới bản build trên S3, và luồng API qua Application Load Balancer tới container Java trên ECS Fargate. <br> - Xác định ECR là nơi lưu image và ghi lại các quyền cùng cấu hình backend cần khi chạy. | 26/10/2026 | 26/10/2026 | [Kiến trúc dự án](../../5-workshop/5.1-overview/5.1.1-project-architecture/) |
| 2 | **Chuẩn bị quyền truy cập AWS cho nhóm** <br> - Chuẩn bị quyền IAM và MFA cho dự án. Kiểm tra danh tính CLI và Region Singapore trước khi tạo tài nguyên. | 27/10/2026 | 27/10/2026 | [Quyền IAM và MFA](../../5-workshop/5.2-prerequisites/5.2.2-iam-access-and-mfa/) |
| 3 | **Cảnh báo ngân sách tháng** <br> - Tạo ngân sách chi phí theo tháng trong AWS Budgets cho tài khoản dự án. Kiểm tra các ngưỡng và email nhận cảnh báo. | 28/10/2026 | 28/10/2026 | [Ngân sách và chi phí](../../5-workshop/5.2-prerequisites/5.2.3-budget-and-costs/) |
| 4 | **Chuẩn bị bản build frontend để đưa lên S3** <br> - Chuẩn bị bản build Vite và kiểm tra thư mục `dist/`, gồm `index.html` và các tệp đi kèm. Dựa trên cấu trúc này để lên phương án dùng bucket S3 private làm origin cho CloudFront. | 29/10/2026 | 29/10/2026 | [Mã nguồn và công cụ](../../5-workshop/5.2-prerequisites/5.2.4-source-code-and-tools/) <br> [S3 frontend](../../5-workshop/5.9-s3-frontend/) |
| 5 | **Tên miền dự án và callback thanh toán** <br> - Ghi lại tên miền đã đăng ký và các hostname dùng cho website và API. Xác định callback SePay cần endpoint HTTPS khi hoàn tất DNS. | 30/10/2026 | 30/10/2026 | [Đăng ký tên miền](../../5-workshop/5.3-external-services/5.3.5-domain-registrar/) <br> [Cấu hình SePay](../../5-workshop/5.3-external-services/5.3.4-sepay/) |
| 6 | **Xác định quyền triển khai và quyền khi chạy** <br> - Liệt kê các quyền cần để đưa frontend lên S3, phát hành image backend và khởi chạy ECS task. Phân riêng quyền triển khai và quyền của mã ứng dụng lúc chạy. | 31/10/2026 | 31/10/2026 | [Dịch vụ và luồng dữ liệu](../../5-workshop/5.1-overview/5.1.2-services-and-data-flow/) <br> [IAM và Secrets Manager](../../5-workshop/5.5-iam-secrets/) |

### Kết quả đạt được tuần 7:

- Xác định luồng triển khai giao diện qua S3 và CloudFront, cùng luồng triển khai Java API qua ECR, ECS Fargate và Application Load Balancer.
- Chuẩn bị quyền AWS cho nhóm, thiết lập ngân sách tháng và ghi lại yêu cầu của bản build frontend và tên miền.
