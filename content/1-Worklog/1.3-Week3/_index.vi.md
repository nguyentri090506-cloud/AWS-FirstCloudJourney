---
title: "Báo cáo công việc Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- Thực hành kiểm tra tài nguyên lab bằng AWS CLI và nhóm tài nguyên theo tag.
- Thực hành Secrets Manager và kiểm soát truy cập S3 bằng dữ liệu mẫu.
- Lên bản thiết kế đầu tiên cho sáu màn hình mua hàng và theo dõi đơn trên Figma.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **AWS CLI và bố cục trang giới thiệu** <br> - **Lab:** Kiểm tra danh tính và Region đang dùng, rồi liệt kê tài nguyên S3 và EC2 của bài lab bằng CLI. <br> - **Figma:** Lên bố cục header, hero, phần xem trước danh mục và các nút dẫn vào khu vực mua hàng. | 28/09/2026 | 28/09/2026 | [Lab AWS CLI](https://000011.awsfcaj.com/) <br> [Thiết kế Figma](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 2 | **Gắn tag tài nguyên và thiết kế trang thương hiệu và sản phẩm** <br> - **Lab:** Gắn tag cho tài nguyên mẫu và dùng bộ lọc tag để kiểm tra tài nguyên nào xuất hiện trong Resource Groups. <br> - **Figma:** Phác thảo danh sách thương hiệu và lưới sản phẩm trên trang chi tiết thương hiệu. | 29/09/2026 | 29/09/2026 | [Lab quản lý tag](https://000027.awsfcaj.com/) <br> [Thiết kế Figma](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 3 | **Secrets Manager và trang danh mục** <br> - **Lab:** Xem ví dụ RDS, xác định cách secret lưu thông tin kết nối database thử nghiệm và quyền cần có để đọc secret. <br> - **Figma:** Thiết kế thanh danh mục, lưới sản phẩm và các bộ lọc cho trang danh mục. | 30/09/2026 | 30/09/2026 | [Lab Secrets Manager](https://000096.awsfcaj.com/) <br> [Thiết kế Figma](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 4 | **Dùng secret mẫu trong Fargate và phác thảo trang thanh toán** <br> - **Lab:** Cấu hình task mẫu lấy giá trị từ Secrets Manager và kiểm tra trạng thái task. <br> - **Figma:** Lên bố cục phần tóm tắt thanh toán, mã QR và trạng thái đang chờ xác nhận. | 01/10/2026 | 01/10/2026 | [Lab Secrets Manager](https://000096.awsfcaj.com/) <br> [Thiết kế Figma](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 5 | **Bảo vệ kết nối S3 và thiết kế trang trạng thái đơn hàng** <br> - **Lab:** Xem bucket policy yêu cầu HTTPS và kiểm tra truy cập bucket mẫu qua HTTPS. <br> - **Figma:** Phác thảo phần chi tiết đơn, nhãn trạng thái và thông tin kiện hàng. | 02/10/2026 | 02/10/2026 | [Lab bảo mật S3](https://000069.awsfcaj.com/) <br> [Thiết kế Figma](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 6 | **Quyền truy cập S3 và thiết kế trang lịch sử đơn hàng** <br> - **Lab:** Bật Block Public Access trên bucket mẫu và kiểm tra khác biệt giữa truy cập đã xác thực và truy cập công khai. <br> - **Figma:** Thiết kế danh sách đơn đang xử lý và đơn đã qua, kèm trạng thái trống và lối vào chi tiết đơn. | 03/10/2026 | 03/10/2026 | [Lab bảo mật S3](https://000069.awsfcaj.com/) <br> [Thiết kế Figma](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |

### Kết quả đạt được tuần 3:

- Dùng CLI và tag để xác định tài nguyên lab, đồng thời kiểm tra cách Fargate task đọc secret mẫu.
- Kiểm tra cấu hình HTTPS và quyền truy cập công khai trên bucket S3 của bài lab.
- Lên bản thiết kế các trang giới thiệu, thương hiệu và sản phẩm, danh mục, thanh toán, trạng thái đơn hàng và lịch sử đơn hàng trên Figma.
