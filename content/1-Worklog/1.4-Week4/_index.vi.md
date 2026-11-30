---
title: "Báo cáo công việc Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Thực hành truy cập S3 qua VPC Endpoint, thu thập VPC Flow Logs và kiểm tra website mẫu qua CloudFront.
- Hoàn thiện thiết kế Figma trong ba ngày đầu và nối các luồng xem sản phẩm, thanh toán, theo dõi đơn.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **S3 Gateway Endpoint và rà thiết kế khu vực mua hàng** <br> - **Lab:** Thêm S3 Gateway Endpoint vào VPC của bài thực hành và kiểm tra route tới prefix list của S3. <br> - **Figma:** Chỉnh trang giới thiệu, trang thương hiệu và sản phẩm, và trang danh mục, đồng bộ thẻ sản phẩm và thành phần bộ lọc giữa các màn hình. | 05/10/2026 | 05/10/2026 | [S3 Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) <br> [Thiết kế Figma](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 2 | **Giới hạn truy cập S3 và hoàn thiện trang thanh toán** <br> - **Lab:** Giới hạn bucket mẫu nhận truy cập qua endpoint của bài lab và kiểm tra bằng danh tính IAM được cấp quyền. <br> - **Figma:** Hoàn thiện màn hình xem lại đơn và thanh toán QR, gồm trạng thái chờ xác nhận và thao tác quay về chi tiết đơn. | 06/10/2026 | 06/10/2026 | [Lab bảo mật S3](https://000069.awsfcaj.com/) <br> [S3 Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) <br> [Thiết kế Figma](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 3 | **VPC Flow Logs và hoàn thiện hai màn hình đơn hàng** <br> - **Lab:** Bật Flow Logs trong VPC của bài lab và tạo lưu lượng thử để có bản ghi. <br> - **Figma:** Hoàn thiện trang trạng thái đơn hàng và trang lịch sử đơn hàng, rồi nối danh sách đơn, chi tiết đơn và trạng thái thanh toán trong prototype. | 07/10/2026 | 07/10/2026 | [Lab VPC Flow Logs](https://000074.awsfcaj.com/) <br> [Thiết kế Figma](https://www.figma.com/design/slN9sK1TVVTINvDzn1sA81/Generate-UI?node-id=0-1) |
| 4 | **Đọc bản ghi VPC Flow Logs** <br> - **Lab:** Đối chiếu địa chỉ nguồn, đích và cổng với lưu lượng thử. So sánh bản ghi có trạng thái `ACCEPT` và `REJECT`. | 08/10/2026 | 08/10/2026 | [Lab VPC Flow Logs](https://000074.awsfcaj.com/) |
| 5 | **Tạo CloudFront distribution** <br> - **Lab:** Dùng bucket S3 làm origin cho website mẫu và kiểm tra CloudFront distribution trả về `index.html`. | 09/10/2026 | 09/10/2026 | [Lab CloudFront với S3](https://000094.awsfcaj.com/) |
| 6 | **Kiểm tra và dọn tài nguyên lab CloudFront** <br> - **Lab:** Kiểm tra distribution phân phối được trang thử và các tệp đi kèm, rồi dọn tài nguyên CloudFront và S3 theo bài lab. | 10/10/2026 | 10/10/2026 | [Lab CloudFront với S3](https://000094.awsfcaj.com/) |

### Kết quả đạt được tuần 4:

- Kiểm tra route của S3 Endpoint, tìm bản ghi lưu lượng trong Flow Logs và thử phân phối website mẫu từ S3 qua CloudFront.
- Hoàn thiện sáu màn hình Figma và rà các điểm chuyển màn hình trước khi bắt đầu lập trình frontend.
