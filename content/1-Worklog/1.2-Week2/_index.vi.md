---
title: "Báo cáo công việc Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Thực hành lưu trữ website tĩnh với S3 và CloudFront, kết nối cơ sở dữ liệu RDS và triển khai WordPress trên Lightsail.
- Quan sát cách EC2 Auto Scaling đăng ký target với bộ cân bằng tải và thực hành xem log, cấu hình alarm trên CloudWatch.
- Cấu hình endpoint và quy tắc chuyển tiếp của Route 53 Resolver, sau đó kiểm tra phân giải DNS giữa các mạng trong bài lab.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Website tĩnh với Amazon S3 và CloudFront** <br> - Tải tệp website tĩnh của bài lab lên S3 và kiểm tra cấu hình truy cập của bucket. <br> - Tạo CloudFront distribution dùng bucket S3 làm origin, sau đó mở URL của distribution để kiểm tra website hiển thị. | 21/09/2026 | 22/09/2026 | [Lab website tĩnh trên S3](https://000057.awsfcaj.com/) <br> [Lab CloudFront với S3](https://000094.awsfcaj.com/) |
| 2 | **Kết nối và khôi phục cơ sở dữ liệu Amazon RDS** <br> - Theo lab RDS, chuẩn bị DB subnet group và security group, sau đó kiểm tra cách ứng dụng mẫu trên EC2 kết nối đến endpoint của cơ sở dữ liệu. <br> - Kiểm tra trạng thái sao lưu, khôi phục snapshot thành một DB instance riêng và xác nhận instance này có endpoint riêng. | 23/09/2026 | 23/09/2026 | [Lab Amazon RDS](https://000005.awsfcaj.com/) |
| 3 | **Triển khai website bằng Amazon Lightsail** <br> - Theo bài lab WordPress trên Lightsail, tìm hiểu cách khởi tạo instance và gắn địa chỉ IP tĩnh. <br> - Xem cách dùng snapshot để chuyển website thử nghiệm sang instance lớn hơn và xác định tài nguyên cần dọn sau lab. | 24/09/2026 | 24/09/2026 | [Lab Amazon Lightsail](https://000045.awsfcaj.com/) |
| 4 | **Application Load Balancer và EC2 Auto Scaling** <br> - Thiết lập launch template, target group có health check và Application Load Balancer cho bài lab EC2 Auto Scaling. <br> - Thay đổi số lượng instance mong muốn và quan sát khi các EC2 instance mới được đăng ký vào target group và vượt qua health check. | 25/09/2026 | 25/09/2026 | [Lab EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 5 | **Chỉ số, log và cảnh báo trên CloudWatch** <br> - Tìm log stream rồi dùng truy vấn CloudWatch Logs Insights cơ bản để lọc sự kiện. <br> - Chọn một chỉ số trên CloudWatch, đặt ngưỡng cho alarm của bài lab và kiểm tra trạng thái alarm trên console. | 26/09/2026 | 26/09/2026 | [Lab Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 6 | **Hybrid DNS với Route 53 Resolver** <br> - Tạo inbound endpoint và outbound endpoint, sau đó liên kết quy tắc chuyển tiếp DNS với VPC của bài lab. <br> - Chạy truy vấn DNS từ các mạng thử nghiệm và kiểm tra truy vấn nào đi qua inbound endpoint, truy vấn nào đi qua outbound endpoint. | 27/09/2026 | 27/09/2026 | [Lab Hybrid DNS](https://000010.awsfcaj.com/) |

### Kết quả đạt được tuần 2:

- Kiểm tra website tĩnh qua CloudFront, thực hành kết nối và khôi phục cơ sở dữ liệu RDS, đồng thời tìm hiểu quy trình snapshot trên Lightsail.
- Quan sát việc đăng ký target và health check khi EC2 co giãn, truy vấn log CloudWatch và kiểm tra trạng thái alarm của một chỉ số.
- Theo dõi đường đi của truy vấn DNS giữa các mạng thử nghiệm qua endpoint và quy tắc chuyển tiếp của Route 53 Resolver.
