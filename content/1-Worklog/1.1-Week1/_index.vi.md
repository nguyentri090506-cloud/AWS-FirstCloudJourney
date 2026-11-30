---
title: "Báo cáo công việc Tuần 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

- Thực hành bảo vệ tài khoản AWS, đặt ngân sách chi phí và kiểm tra quyền truy cập IAM.
- Tạo VPC và subnet cho bài lab, sau đó khởi tạo EC2 và kiểm tra kết nối mạng, lưu trữ.
- Kiểm tra quyền truy cập S3 từ EC2 qua IAM role và xác nhận danh tính, Region đang dùng trong CloudShell.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Thiết lập tài khoản AWS và cảnh báo chi phí** <br> - Ôn về Region và Availability Zone, thiết lập MFA cho tài khoản thực hành và tìm các mục Billing, Support trên console. <br> - Tạo ngân sách chi phí theo tháng trong AWS Budgets và kiểm tra địa chỉ nhận email cùng ngưỡng cảnh báo. | 14/09/2026 | 15/09/2026 | [Tạo tài khoản AWS](https://000001.awsfcaj.com/) <br> [Lab AWS Budgets](https://000007.awsfcaj.com/) <br> [AWS Support](https://000009.awsfcaj.com/) |
| 2 | **Quản lý quyền truy cập bằng IAM** <br> - Tạo IAM group và user thử nghiệm, gắn policy và kiểm tra user được phép thực hiện những thao tác nào. <br> - Chuyển sang IAM role của bài lab và so sánh quyền trước và sau khi đổi role. | 15/09/2026 | 16/09/2026 | [Lab IAM](https://000002.awsfcaj.com/) |
| 3 | **VPC, subnet và định tuyến** <br> - Tạo VPC với public subnet và private subnet, gắn Internet Gateway và liên kết mỗi subnet với route table tương ứng. <br> - Kiểm tra các route và quy tắc security group ảnh hưởng thế nào đến kết nối của instance trong bài lab. | 16/09/2026 | 17/09/2026 | [Lab Amazon VPC](https://000003.awsfcaj.com/) |
| 4 | **Khởi tạo và kiểm tra EC2** <br> - Chọn Amazon Linux AMI và loại instance, khởi tạo EC2 rồi kiểm tra kết nối đến instance. <br> - Xác định EBS volume đang gắn với instance và thực hành tạo snapshot. | 17/09/2026 | 18/09/2026 | [Lab Amazon EC2](https://000004.awsfcaj.com/) |
| 5 | **Truy cập S3 từ EC2 bằng IAM role** <br> - Tạo IAM role có quyền truy cập bucket S3 của bài lab và gắn role vào instance qua instance profile. <br> - Dùng AWS CLI trên instance để xác nhận danh tính đang dùng và liệt kê các object trong bucket. | 18/09/2026 | 19/09/2026 | [Lab IAM role cho EC2](https://000048.awsfcaj.com/) |
| 6 | **AWS CloudShell và kiểm tra bằng CLI** <br> - Mở CloudShell tại Region của bài lab và chạy `aws sts get-caller-identity` để kiểm tra tài khoản và danh tính trước khi dùng CLI. <br> - Thực hành tạo và xem nội dung tệp thử trong CloudShell, sau đó chạy một lệnh AWS CLI chỉ đọc để làm quen với việc kiểm tra kết quả và quyền truy cập. | 19/09/2026 | 20/09/2026 | [Hướng dẫn AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html) |

### Kết quả đạt được tuần 1:

- Thực hành thiết lập MFA, đặt cảnh báo chi phí và so sánh quyền của user thử nghiệm với quyền sau khi chuyển role.
- Thiết lập mạng cho bài lab, kiểm tra kết nối đến EC2 và thực hành tạo EBS snapshot.
- Xác nhận danh tính và quyền truy cập S3 từ EC2, đồng thời kiểm tra danh tính và Region trong CloudShell.
