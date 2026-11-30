---
title: "Báo cáo công việc Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Thực hành theo dõi request bằng WAF, mã hóa S3 bằng KMS và chuyển thông điệp qua SNS/SQS trên tài nguyên mẫu.
- Lập trình trang giới thiệu, trang thương hiệu và sản phẩm, và trang danh mục cho frontend Bite to Business.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Web ACL của WAF và bố cục trang giới thiệu** <br> - **Lab:** Gắn Web ACL có managed rule group vào ứng dụng mẫu và kiểm tra danh sách rule. <br> - **Frontend:** Lập trình trang giới thiệu với phần đầu trang, khối nội dung nổi bật và phần xem trước sản phẩm. | 12/10/2026 | 12/10/2026 | [Lab AWS WAF](https://000026.awsfcaj.com/) |
| 2 | **WAF Count và điều hướng trang giới thiệu** <br> - **Lab:** Đặt rule thử ở chế độ Count, gửi request thông thường tới ứng dụng mẫu rồi xem metrics và sampled requests. <br> - **Frontend:** Thêm phần nhóm khách hàng, nút kêu gọi hành động và điều hướng từ trang giới thiệu đến danh mục sản phẩm. | 13/10/2026 | 13/10/2026 | [Lab AWS WAF](https://000026.awsfcaj.com/) |
| 3 | **Mã hóa KMS và danh sách thương hiệu** <br> - **Lab:** Tạo KMS key, tải object mẫu lên S3 với SSE-KMS rồi kiểm tra cấu hình mã hóa của object. <br> - **Frontend:** Lập trình trang danh sách thương hiệu với thẻ thương hiệu, ô tìm kiếm và bộ lọc danh mục. | 14/10/2026 | 14/10/2026 | [Lab AWS KMS](https://000033.awsfcaj.com/) |
| 4 | **Quyền KMS và danh sách sản phẩm theo thương hiệu** <br> - **Lab:** So sánh kết quả truy cập object mã hóa khi dùng các danh tính lab có quyền S3 và KMS khác nhau. <br> - **Frontend:** Lập trình trang chi tiết thương hiệu với lưới sản phẩm, sắp xếp và trạng thái tải dữ liệu. | 15/10/2026 | 15/10/2026 | [Lab AWS KMS](https://000033.awsfcaj.com/) |
| 5 | **Subscription SNS và trang danh mục** <br> - **Lab:** Đăng ký hàng đợi SQS thử nghiệm với SNS topic, gửi thông điệp mẫu và kiểm tra thông điệp tới queue. <br> - **Frontend:** Lập trình thanh danh mục và khu vực kết quả sản phẩm trên trang danh mục. | 16/10/2026 | 16/10/2026 | [Lab SNS và SQS](https://000077.awsfcaj.com/) |
| 6 | **SNS fan-out và bộ lọc danh mục** <br> - **Lab:** Theo bài fan-out để kiểm tra các queue đã đăng ký nhận cùng một sự kiện mẫu như thế nào. <br> - **Frontend:** Nối lựa chọn danh mục với bộ lọc sản phẩm và kiểm tra trạng thái tải, trống, lỗi khi chuyển danh mục. | 17/10/2026 | 17/10/2026 | [Lab SNS và SQS](https://000077.awsfcaj.com/) |

### Kết quả đạt được tuần 5:

- Đọc kết quả rule WAF, kiểm tra quyền đọc object mã hóa bằng KMS và theo dõi thông điệp mẫu từ SNS tới SQS.
- Hoàn thành các phần của trang giới thiệu, danh sách thương hiệu, lưới sản phẩm và bộ lọc danh mục trên frontend.
