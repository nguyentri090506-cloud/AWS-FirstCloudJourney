---
title: "Báo cáo công việc Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Đóng gói ứng dụng mẫu, đẩy image lên ECR và thực hành cách ECS Fargate khởi chạy, cập nhật ứng dụng.
- Lập trình luồng thanh toán khách hàng cùng hai trang trạng thái đơn hàng và lịch sử đơn hàng.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Build container mẫu và bắt đầu checkout** <br> - **Lab:** Build image mẫu trên máy, chạy container và kiểm tra cổng được ánh xạ cùng phản hồi của ứng dụng. <br> - **Frontend:** Lập trình các bước checkout, danh sách giỏ hàng và biểu mẫu kiện hàng trên trang giỏ hàng. | 19/10/2026 | 19/10/2026 | [Lab Docker](https://000015.awsfcaj.com/) |
| 2 | **Đẩy image mẫu và chuẩn bị giao diện thanh toán** <br> - **Lab:** Gắn tag cho image mẫu, đẩy lên repository ECR của bài lab và kiểm tra tag trong registry. <br> - **Frontend:** Xây dựng phần xem lại báo giá và luồng chuyển từ checkout sang màn hình thanh toán QR của đơn. | 20/10/2026 | 20/10/2026 | [Lab Docker và AWS Fargate](https://000067.awsfcaj.com/) |
| 3 | **Task definition Fargate và trạng thái thanh toán** <br> - **Lab:** Kiểm tra image, cổng, tài nguyên và execution role trong task definition mẫu, rồi dùng cấu hình đó chạy service lab. <br> - **Frontend:** Lập trình trạng thái chờ thanh toán, tải lại dữ liệu sau khi xác nhận thành công và xử lý khi không lấy được thông tin thanh toán. | 21/10/2026 | 21/10/2026 | [Lab Docker và AWS Fargate](https://000067.awsfcaj.com/) |
| 4 | **Cân bằng tải ECS và trang trạng thái đơn hàng** <br> - **Lab:** Kiểm tra target group của service mẫu và xác nhận request thử đến được task đang hoạt động. <br> - **Frontend:** Lập trình nhãn trạng thái đơn, trạng thái thanh toán và danh sách kiện hàng trên trang trạng thái đơn hàng. | 22/10/2026 | 22/10/2026 | [Lab Docker và AWS Fargate](https://000067.awsfcaj.com/) |
| 5 | **Revision của ECS task và trang lịch sử đơn hàng** <br> - **Lab:** So sánh các revision của task definition và theo dõi service events khi bài lab thay task trong lần cập nhật. <br> - **Frontend:** Lập trình danh sách đơn đang xử lý và đơn đã qua trên trang lịch sử đơn hàng, kèm phân trang và liên kết đến chi tiết đơn. | 23/10/2026 | 23/10/2026 | [Cập nhật ECS service](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/update-service-parameters.html) |
| 6 | **Đọc log bài lab và kiểm tra điều hướng đơn hàng** <br> - **Lab:** Xác định log stream của ECS task mẫu rồi đối chiếu log container với service events để kiểm tra lúc khởi động. <br> - **Frontend:** Rà điều hướng từ lịch sử đơn sang trạng thái và thanh toán, đồng thời kiểm tra giao diện tải và trống trên trình duyệt. | 24/10/2026 | 24/10/2026 | [Log ECS trên CloudWatch](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html) |

### Kết quả đạt được tuần 6:

- Theo dõi container mẫu từ bước build cục bộ qua ECR và ECS Fargate, rồi kiểm tra trạng thái task sau khi đổi revision.
- Lập trình màn hình checkout, thanh toán QR, trạng thái đơn và kiện hàng, cùng danh sách đơn đang xử lý và đơn đã qua.
