---
title: "Event 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài thu hoạch: Buổi MEET UP

Buổi meetup tháng 11 tập trung vào những việc phải chuẩn bị khi đưa một AI agent từ bản demo sang hệ thống có người dùng thật.

### Thông tin sự kiện

| Mục          | Thông tin                                         |
| ------------ | ------------------------------------------------- |
| Ngày tổ chức | 14/11/2026                                        |
| Thời gian    | 09:00–12:00 (UTC+7)                               |
| Địa điểm     | Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh |
| Vai trò      | Người tham dự                                     |

### Mục tiêu sự kiện

- Xác định các việc cần làm khi đưa một AI agent từ bản thử sang hệ thống có người dùng thật.
- Hiểu vai trò của Strands và Bedrock AgentCore đối với việc xây agent, vận hành, quản lý quyền, kết nối công cụ, lưu bộ nhớ và theo dõi.
- Biết cách đặt tiêu chí kết quả và chọn tình huống kiểm thử cho cả yêu cầu thông thường lẫn yêu cầu dễ gặp lỗi.

### Diễn giả

- **Khang Dương** – Thành viên FCAJ.
- **Nguyễn Lâm Anh** – AI Engineer tại FCAJ.
- **Trần Phương Huyền** – AI Engineer Fresher tại FPT Software.
- **Nguyễn Quốc Bảo** – Cloud Engineer tại AWS First Cloud AI Journey.
- **Huỳnh An Khương** – AI Engineer tại FPT Software.

### Ghi chép từ bốn phiên chia sẻ

#### 1. Những việc phát sinh khi đưa bản thử vào sử dụng

Anh Khang Dương so sánh bản thử với việc nấu ở nhà và hệ thống production với việc vận hành một chuỗi nhà hàng. Ví dụ dễ hình dung vì khi có người dùng thật, nhóm phải tính đến lượng yêu cầu thay đổi, tài nguyên hiện có và chất lượng đầu ra cùng lúc. Phần này đề cập luồng dữ liệu, quyền truy cập, giám sát, khôi phục và chi phí.

Một ví dụ là cách chia việc cho model. Việc cần quyết định phức tạp có thể giao cho model mạnh hơn, còn bước đơn giản dùng model nhỏ. Một số câu hỏi lặp có thể dùng lại kết quả nếu dữ liệu cho phép. Với mỗi phương án, nhóm vẫn cần đo xem người dùng có nhận được kết quả hữu ích sau khi tối ưu thời gian hoặc chi phí không.

#### 2. Xây agent và chạy trên nền tảng dùng chung

Anh Nguyễn Lâm Anh dùng ví dụ nền tảng dùng chung để giải thích lý do nhiều nhóm có thể dùng cùng một bộ hạ tầng. Strands là phần kết nối model với công cụ trong ứng dụng, chẳng hạn công cụ tra cứu đơn hàng. Bedrock AgentCore Runtime cung cấp môi trường chạy, tách các phiên và hỗ trợ co giãn.

Em ghi lại phần nhóm ứng dụng vẫn phải làm. Nhóm đặt quy tắc nghiệp vụ, chọn công cụ agent được gọi và kiểm tra đầu vào lẫn đầu ra. Runtime chạy agent, còn kết quả tra cứu đơn hoặc câu trả lời có đúng với nghiệp vụ hay không vẫn cần phía ứng dụng kiểm tra.

#### 3. Đánh giá agent bằng công việc thực tế

Chị Trần Phương Huyền trình bày ví dụ Cox Automotive dùng một nền tảng chung cho nhiều agent. Ví dụ Mobileye giữ dữ liệu ticket trong hệ thống nội bộ và dùng agent chạy trên cloud để hỗ trợ xử lý. Mỗi trường hợp có dữ liệu đầu vào và mục tiêu khác nhau nên cũng cần cách đánh giá riêng.

Em hiểu vì sao cần đặt mục tiêu trước khi chạy thử. Một câu trả lời có thể nghe đầy đủ dù agent đã hiểu sai yêu cầu hoặc gọi nhầm công cụ. Khi có bản ghi từng bước và tiêu chí để đối chiếu kết quả, nhóm có căn cứ để quyết định khi nào agent đủ sẵn sàng.

#### 4. Phân rõ quyền, công cụ, bộ nhớ và trace

Anh Nguyễn Quốc Bảo và anh Huỳnh An Khương giải thích các thành phần chính của AgentCore. Identity xử lý ai được gọi agent và agent được truy cập gì. Gateway kết nối công cụ. Memory lưu thông tin để dùng ở phiên sau. Observability giúp xem lại lượt gọi công cụ, lượt gọi model và mức sử dụng.

Em hình dung các thành phần đó qua một lần tra cứu đơn. Có người đưa yêu cầu, công cụ đọc dữ liệu, ngữ cảnh cần cho lần tra cứu và trace ghi lại các bước. Khi có sai sót, các phần đó cho em biết cần mở thông tin ở đâu để kiểm tra.

### Bài học em ghi lại

- Chọn luồng người dùng mà agent cần xử lý và đặt tiêu chí kết quả trước khi chọn dịch vụ.
- Liệt kê dữ liệu và công cụ cần dùng, rồi xác định phạm vi truy cập và thao tác cần người duyệt.
- Ghi trace đủ để xem lại câu trả lời sai, bước chạy chậm và lượt gọi model có thể tránh.

### Cảm nhận

Nếu chuẩn bị agent tra cứu đơn hàng, em sẽ thử một yêu cầu thiếu mã đơn và một yêu cầu mà công cụ tra cứu không phản hồi kịp. Em muốn biết agent trả lời gì, có chọn được bước tiếp theo hợp lý không và trace có cho thấy lý do không. Em có thể bắt đầu các bài kiểm tra đó từ bản demo đang chạy được.

Câu em muốn hỏi trước lúc bàn giao tính năng là nếu ngày mai câu trả lời bị sai thì người xem sau sẽ mở phần nào để hiểu nguyên nhân. Với em, một bản ghi lần được tới bước xảy ra lỗi cũng là một phần quan trọng khi đưa tính năng vào sử dụng.

---

![Check-in tại sự kiện](/images/4-EventParticipated/4.5-Event5/check-in.webp)

_Check-in tại sự kiện_
