---
title: "Báo cáo công việc Tuần 10"
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Tìm hiểu cách S3, CloudFront, Route 53 và ACM phối hợp để phân phối frontend qua HTTPS.
- Tìm hiểu cách CloudFront định tuyến request của frontend và API, cùng cách GitHub Actions phát hành bản cập nhật cho hai phần.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc             | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------------------- | ------------ | --------------- | -------------- |
| 1   | **Tìm hiểu quyền truy cập AWS từ GitHub Actions** <br> - Đọc cách GitHub OIDC cho phép workflow đảm nhận IAM role triển khai frontend và backend. Theo dõi ví dụ backend từ image gắn tag theo commit trên ECR đến bước cập nhật ECS service. | 16/11/2026   | 16/11/2026      | [GitHub OIDC và IAM role](../../5-workshop/5.14-cicd/5.14.1-github-oidc/) <br> [CI/CD với GitHub Actions](../../5-workshop/5.14-cicd/) |
| 2   | **Tìm hiểu S3 private làm origin cho CloudFront** <br> - Tìm hiểu cách đưa bản build Vite lên bucket S3 private và cách CloudFront dùng Origin Access Control để đọc tệp. Ghi lại nơi chọn trang mặc định. | 17/11/2026   | 17/11/2026      | [S3 frontend](../../5-workshop/5.9-s3-frontend/) <br> [Origin và OAC](../../5-workshop/5.10-cloudfront-dns/5.10.2-origins-and-oac/) |
| 3   | **Tìm hiểu bản ghi tên miền và chứng chỉ HTTPS** <br> - Xem cách bản ghi alias của Route 53 trỏ tên miền website và API đến đúng đích. Ghi lại lý do chứng chỉ CloudFront cấp ở us-east-1 còn chứng chỉ ALB cấp tại Region của ALB. | 18/11/2026   | 18/11/2026      | [Chứng chỉ ACM cho CloudFront](../../5-workshop/5.10-cloudfront-dns/5.10.1-acm-certificate-for-cloudfront/) <br> [Bản ghi Route 53](../../5-workshop/5.10-cloudfront-dns/5.10.6-route53-records/) |
| 4   | **Tìm hiểu cách CloudFront xử lý đường dẫn frontend và API** <br> - So sánh cách CloudFront xử lý trang tĩnh và yêu cầu API. Tìm hiểu cách rewrite giúp tải lại trang frontend và vì sao behavior của API chuyển request đến ALB khi tắt cache. | 19/11/2026   | 19/11/2026      | [Behavior cho API](../../5-workshop/5.10-cloudfront-dns/5.10.4-api-behavior/) <br> [Function cho SPA](../../5-workshop/5.10-cloudfront-dns/5.10.5-spa-rewrite-function/) |
| 5   | **Tìm hiểu quy trình phát hành frontend** <br> - Đọc ví dụ GitHub Actions để hiểu các bước build frontend, đồng bộ tệp lên S3 và yêu cầu làm mới cache CloudFront. Ghi lại nơi xem kết quả từng bước. | 20/11/2026   | 20/11/2026      | [Build frontend và tải lên S3](../../5-workshop/5.14-cicd/5.14.4-frontend-build-and-s3/) <br> [CloudFront invalidation](../../5-workshop/5.14-cicd/5.14.5-cloudfront-invalidation/) |
| 6   | **Tìm hiểu các bước cần kiểm tra sau khi phát hành** <br> - Đọc danh sách kiểm tra cho trang giới thiệu, liên kết mở trực tiếp đến các trang mua hàng và endpoint kiểm tra tình trạng API. Ghi lại cách lần về CloudFront hoặc ECS nếu một bước kiểm tra lỗi. | 21/11/2026 | 21/11/2026 | [Kiểm tra CloudFront distribution](../../5-workshop/5.10-cloudfront-dns/5.10.7-distribution-validation/) <br> [Triển khai ECS](../../5-workshop/5.14-cicd/5.14.3-ecs-deployment/) |

### Kết quả đạt được tuần 10:

- Tóm tắt được cách tên miền trỏ đến CloudFront, cách CloudFront đọc tệp từ S3 private và cách request API đi tới ALB.
- Xác định được các bước trong từng workflow GitHub Actions và ghi lại những điểm cần kiểm tra sau khi phát hành.
