---
title: "Báo cáo công việc Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Kiểm tra website tĩnh của bài lab qua URL CloudFront và xem cách đưa WordPress lên Lightsail.
- Dựa vào endpoint của RDS và health check của bộ cân bằng tải để kiểm tra bản khôi phục và biết khi nào EC2 mới có thể nhận lưu lượng.
- Đọc sự kiện trong log, xem trạng thái cảnh báo trên CloudWatch và kiểm tra đường đi của truy vấn DNS giữa các mạng lab.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Kiểm tra website qua URL CloudFront** <br> - Đưa các tệp của website mẫu lên S3 và xem lại thiết lập truy cập của bucket. <br> - Trỏ CloudFront distribution về bucket, rồi mở URL của distribution để xác nhận trang tải được. | 21/09/2026 | 22/09/2026 | [Lab website tĩnh trên S3](https://000057.awsfcaj.com/) <br> [Lab CloudFront với S3](https://000094.awsfcaj.com/) |
| 2 | **Xác định endpoint của RDS sau khi khôi phục** <br> - Chuẩn bị DB subnet group và security group rồi kiểm tra endpoint mà ứng dụng mẫu trên EC2 dùng để kết nối. <br> - Xem trạng thái sao lưu, khôi phục snapshot thành một DB instance riêng và đối chiếu endpoint của bản khôi phục với bản gốc. | 23/09/2026 | 23/09/2026 | [Lab Amazon RDS](https://000005.awsfcaj.com/) |
| 3 | **Xem cách thiết lập WordPress trên Lightsail** <br> - Theo các bước trong lab để tìm hiểu cách tạo WordPress instance và gắn IP tĩnh. <br> - Xem cách dùng snapshot để chuyển website thử sang instance lớn hơn, rồi ghi lại những tài nguyên cần dọn sau bài lab. | 24/09/2026 | 24/09/2026 | [Lab Amazon Lightsail](https://000045.awsfcaj.com/) |
| 4 | **Kiểm tra khi nào EC2 mới nhận được lưu lượng** <br> - Thiết lập launch template, target group và Application Load Balancer cho bài lab. <br> - Đổi số lượng instance mong muốn của Auto Scaling group, rồi theo dõi EC2 mới được đăng ký vào target group và vượt qua health check. | 25/09/2026 | 25/09/2026 | [Lab EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 5 | **Lọc sự kiện trong log và xem trạng thái cảnh báo** <br> - Mở một log stream và dùng truy vấn Logs Insights đơn giản để lọc các sự kiện cần xem. <br> - Chọn chỉ số cho cảnh báo, đặt ngưỡng và đọc trạng thái của cảnh báo trên CloudWatch console. | 26/09/2026 | 26/09/2026 | [Lab Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 6 | **Theo dõi đường đi của truy vấn DNS giữa hai mạng** <br> - Tạo inbound và outbound endpoint trong Route 53 Resolver, sau đó gắn quy tắc chuyển tiếp DNS vào VPC của bài lab. <br> - Thử phân giải tên miền từ các mạng thử nghiệm để xác định truy vấn nào đi vào qua inbound endpoint và truy vấn nào được chuyển tiếp qua outbound endpoint. | 27/09/2026 | 27/09/2026 | [Lab Hybrid DNS](https://000010.awsfcaj.com/) |

### Kết quả đạt được tuần 2:

- Mở được website mẫu qua URL CloudFront và xác định được khi nào cần IP tĩnh và snapshot trong bài lab WordPress trên Lightsail.
- Xác nhận bản RDS khôi phục có endpoint riêng và quan sát thời điểm các EC2 mới vượt qua health check sau khi đăng ký vào target group.
- Lọc được các sự kiện trong log, đọc trạng thái cảnh báo trên CloudWatch và xác định được hướng đi của từng truy vấn qua Route 53 Resolver.
