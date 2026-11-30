---
title: "Event 2"
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch: AWS Cloud Day and AI

**Địa điểm:** Floor 26, Bitexco Financial Tower, TP. Hồ Chí Minh.

**Thời gian:** 09:00–17:00 (UTC+7), ngày 29/09/2026.

**Vai trò:** Người tham dự.

Ở AWS Cloud Day and AI, em tập trung nghe keynote về cách chọn kiến trúc và các ví dụ doanh nghiệp kiểm tra, vận hành hệ thống sau triển khai.

### Mục tiêu sự kiện

- Hiểu yêu cầu sử dụng và các tình huống lỗi ảnh hưởng thế nào đến việc chọn kiến trúc.
- So sánh cách các nhóm đưa dữ liệu, AI hỗ trợ phát triển phần mềm và hạ tầng cloud vào vận hành.
- Ghi lại các bước em có thể dùng để kiểm tra độ tin cậy, quyền truy cập và chi phí sau khi phát hành.

### Diễn giả

- **Tiến sĩ Werner Vogels** – CTO và Vice President của Amazon, diễn giả keynote.
- **Thai Hong Pham** và **Yen Trinh** – Phụ trách kiến trúc dữ liệu doanh nghiệp và kỹ thuật nền tảng ứng dụng tại VPBank.
- **Đoàn Thế Long** – Senior Manager, Software Engineering tại Techcom Securities (TCBS).
- **Vu Bui** – Technical Director tại Katalon.
- **Nguyễn Trung Trực** và **Huỳnh Văn Toán** – Kỹ sư nền tảng cấp cao và Platform Lead tại GoTymeX.
- Chương trình còn có các Solutions Architect của AWS và diễn giả từ VIB, TechX, Techcom Life cùng một số đơn vị khác.

### Ghi chép từ keynote

#### 1. Chọn cơ sở dữ liệu theo cách truy vấn

Tiến sĩ Werner Vogels kể về sự cố cơ sở dữ liệu tại Amazon để giải thích chuyện gì xảy ra khi nhiều loại công việc dùng chung một công nghệ. Tra theo khóa và truy vấn cần nối dữ liệu đặt ra yêu cầu khác nhau. Ví dụ đó giúp em hiểu vì sao phải nhìn vào kiểu truy vấn, mức nhất quán cần thiết và hành vi khi có lỗi trước khi chọn nơi lưu dữ liệu.

#### 2. Xem cả nhóm request chậm

Thời gian phản hồi trung bình đẹp vẫn có thể đi cùng một nhóm người dùng phải đợi lâu. P99.9 giúp nhìn vào phần chậm của tập request đã quan sát. Em cũng ghi lại ý về GameDay và diễn tập chuyển đổi dự phòng. Khi chủ động tạo tình huống một thành phần phụ thuộc bị lỗi, nhóm có thể xem người dùng bị ảnh hưởng thế nào và hướng dẫn khôi phục có dùng được không.

#### 3. Trách nhiệm của kỹ sư khi có AI hỗ trợ

Phần Renaissance Developer nhắc đến việc hiểu mục tiêu nghiệp vụ, kiểm tra các thành phần phụ thuộc và giải thích lý do chọn một phương án. AI có thể rút ngắn thời gian viết mã. Kỹ sư vẫn cần xem lại thay đổi, kết quả kiểm thử và những gì có thể bị ảnh hưởng khi đưa lên môi trường thật.

### Các ví dụ trong chương trình

#### 1. Chia sẻ dữ liệu giữa các nhóm

VPBank trình bày ví dụ tập hợp dữ liệu từ các kho cũ lên Redshift để phục vụ phân tích. Điều em ghi lại là cần biết nhóm nào sở hữu dữ liệu và nhóm nào có quyền truy cập. Các phiên về S3 và Apache Iceberg cũng nêu những việc phải kiểm tra như độ mới, danh mục dữ liệu và quyền đọc trước khi dùng dữ liệu để ra quyết định.

#### 2. Dùng AI trong quy trình phát triển phần mềm

TCBS chia sẻ cách dùng Kiro và AI-DLC từ lúc chuẩn bị yêu cầu, thiết kế đến lúc kiểm thử và phát hành. Phần của Katalon nói về việc kiểm tra độc lập kết quả AI tạo ra. Điểm chung em ghi lại là người review cần có tiêu chí nghiệm thu và kết quả kiểm tra cụ thể để đối chiếu.

#### 3. Một agent gồm những phần nào

Các phiên về Strands, LangGraph và Bedrock AgentCore nói tới cách gọi công cụ, giữ trạng thái và ghi lại quá trình chạy. MCP và phần truy xuất tài liệu giúp agent có thêm ngữ cảnh để xử lý. Mỗi bước thêm vào cũng là một điểm nhóm cần theo dõi khi agent mất nhiều thời gian hoặc trả sai kết quả.

#### 4. Duyệt thay đổi hạ tầng qua Git

Các ví dụ EKS và GitOps dùng Git để lưu lịch sử thay đổi cấu hình. Em để ý vai trò của pull request, quyền truy cập tạm thời và bước quay lại phiên bản trước. Pull request cho nhóm biết thay đổi gì và ai đã duyệt. Phương án rollback giúp xử lý khi phiên bản đang chạy có hành vi khác lúc kiểm thử.

#### 5. Danh tính và quyền của dịch vụ

Các phiên về danh tính workload đề cập IAM, STS và phiên xác thực ngắn hạn. Khi đọc cấu hình, em cần xem dịch vụ nào gọi tài nguyên nào và thao tác nào cần người duyệt. Đối với agent, phần phân quyền ảnh hưởng trực tiếp đến dữ liệu agent đọc được và việc agent có thể thực hiện.

#### 6. Những phần làm tăng chi phí AI

Các phiên về chi phí nhắc tới prompt dài, thao tác lặp và lượng truy cập tăng đột ngột. Em ghi lại cách chọn model theo độ khó của việc cần làm và theo dõi mức dùng cùng độ trễ, lỗi. Biết chính xác bước nào tốn nhiều chi phí sẽ giúp nhóm chọn chỗ cần chỉnh và đo lại sau khi chỉnh.

#### 7. Lần theo sự cố qua nhiều dịch vụ

GoTymeX minh họa cách ghép trace ứng dụng, chỉ số Datadog và tín hiệu hạ tầng khi điều tra sự cố. Nhóm có thể dùng những dữ liệu đó để thu hẹp nguyên nhân rồi kiểm tra kết quả sau khôi phục. Các phiên về gian lận và sản xuất cũng cho thấy giá trị của việc ghép dữ liệu từ nhiều nguồn trước khi kết luận.

### Những điều em có thể áp dụng

- Viết ra cách ứng dụng được sử dụng và các truy vấn quan trọng trước khi chọn cơ sở dữ liệu hoặc model.
- Đối chiếu thay đổi do AI tạo với tiêu chí nghiệm thu, kết quả kiểm thử và phương án rollback.
- Khi kiểm tra bản phát hành, chọn một luồng người dùng rồi xem cùng các chỉ số vận hành và chi phí để biết số liệu đang nói về phần nào.

### Cảm nhận

Sau keynote, khi thấy biểu đồ phản hồi trung bình đẹp, em muốn hỏi người dùng nào vẫn phải đợi và request mất thời gian ở đâu. Nếu lấy luồng thanh toán làm ví dụ, em sẽ chọn một request chậm rồi lần từ API qua từng thành phần phụ thuộc. Em thấy làm theo một luồng cụ thể dễ hiểu hơn nhìn cả hệ thống qua một biểu đồ tổng hợp.

Các ví dụ doanh nghiệp cũng thay đổi cách em nhìn sơ đồ kiến trúc. Khi nhìn thấy một dịch vụ trên sơ đồ, em sẽ hỏi nó xử lý việc gì, ai được gọi tới và nếu nó lỗi thì nhóm sẽ kiểm tra ở đâu. Đây là những câu em có thể đem vào lúc thảo luận kiến trúc với nhóm.

---

![Đã Check in tại sự kiện](/images/4-EventParticipated/4.2-Event2/check-in.png)

_Đã Check in tại sự kiện_
