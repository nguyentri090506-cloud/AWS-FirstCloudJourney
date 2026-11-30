---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch: The Thinking Behind Building the Bot

Buổi talkshow giải thích cách xây AI agent qua một tình huống cụ thể. Nhóm nghiệp vụ gửi yêu cầu vào lúc nhóm lập trình chưa làm việc, vậy khi ca sau bắt đầu thì lập trình viên cần nhận lại những gì?

### Thông tin sự kiện

| Mục            | Thông tin                                                                      |
| -------------- | ------------------------------------------------------------------------------ |
| Ngày tổ chức   | Thứ Bảy, ngày 26/09/2026                                                       |
| Thời gian      | 09:00–12:00 (UTC+7)                                                            |
| Địa điểm       | Tầng 26, Bitexco Financial Tower, 2 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh |
| Đơn vị tổ chức | CMC Global × VietAWS                                                           |
| Vai trò        | Người tham dự                                                                  |

### Mục tiêu sự kiện

- Tìm hiểu cách AI agent nhận yêu cầu, chọn công cụ và xử lý đến khi có kết quả để lập trình viên xem lại.
- Xác định agent cần bàn giao gì khi nhóm nghiệp vụ và nhóm lập trình làm khác múi giờ.
- Qua phần thử thách và trao đổi nghề nghiệp, hiểu prompt, truy xuất tài liệu và gọi công cụ được dùng ra sao trong công việc Cloud và AI.

### Diễn giả

- **Bùi Nhật Trường** – Technical Leader tại CMC Global.
- **Nguyễn Gia Hưng** – Head of Solutions Architect tại AWS.

### Diễn biến buổi talkshow

#### 1. Từ phần mở đầu buildathon đến thử thách AI Agent

Buổi sáng bắt đầu bằng phần giới thiệu đề bài, tiêu chí chấm và tổng quan về AWS Cloud, GenAI. Sau khi làm quen, mọi người nghe chia sẻ về nghề Cloud và AI, cách học qua dự án và cách tích lũy kinh nghiệm. Phần hỏi đáp có các câu hỏi về AWS, chứng chỉ và nội dung thử thách.

Đến AI Agent Challenge, chương trình chuyển sang prompt, truy xuất tài liệu bằng RAG và cách dùng kho kiến thức. Em ghi lại cách nối các phần này vào một yêu cầu cụ thể. Prompt mô tả việc agent cần làm, còn truy xuất giúp đưa tài liệu liên quan vào lúc xử lý. Cuối buổi có phần giới thiệu tài liệu học và hoạt động cộng đồng. Đây cũng là dịp trao đổi với người tham dự khác và tìm hiểu cơ hội phỏng vấn.

#### 2. Agent dựa vào đâu để chọn bước tiếp theo

Các ví dụ bắt đầu từ một yêu cầu thường được giao cho lập trình viên. Agent cần hiểu mục tiêu, đọc ngữ cảnh, chọn một công cụ được phép dùng rồi xem kết quả trước khi quyết định bước sau. Nhóm xây agent phải đặt giới hạn cho quy trình đó và xác định tới đâu thì coi là hoàn thành.

Ở phần QA, điều có ích là biết phép kiểm tra nào đã chạy và cho kết quả gì. Một dòng cập nhật giúp cả nhóm nắm tiến độ. Kết quả kiểm tra cụ thể giúp người nhận xem lại nhận định đó hoặc tiếp tục điều tra.

#### 3. Demo bàn giao ticket giữa hai múi giờ

Trong demo, nhóm nghiệp vụ gửi ticket khi nhóm lập trình không còn trong giờ làm. Agent nhận yêu cầu, ghi lại tiến độ và vấn đề phát sinh rồi để thông báo cho lập trình viên. Đầu ca sau, người nhận có thể đọc yêu cầu gốc cùng với phần ghi chép của agent.

Điểm em chú ý là thông tin được giữ nguyên mạch khi qua ca mới. Nếu agent gặp một bước chưa xử lý được, vấn đề đó vẫn có thể chuyển sang người phụ trách cùng ngữ cảnh để làm tiếp.

### Những điều em ghi lại từ demo

#### 1. Đặt phạm vi công việc và điểm dừng

Agent cần một nhiệm vụ cụ thể, quyền rõ ràng và điều kiện dừng. Với ticket, kết quả nên có đủ căn cứ để lập trình viên tự kiểm tra lại phần agent báo đã làm.

#### 2. Giữ lịch sử xử lý và tài liệu tra cứu

Trạng thái ticket ghi lại chuyện đã xảy ra trong từng yêu cầu. Kho kiến thức cung cấp hướng dẫn hoặc ví dụ dùng chung. Khi đọc bàn giao, em muốn tra lại được cả hai nếu cần.

#### 3. Xác định thao tác nào cần người duyệt

Cập nhật tiến độ và sửa dữ liệu quan trọng có mức ảnh hưởng khác nhau. Khi thiết kế, cần xác định thao tác nào agent được tự thực hiện, thao tác nào cần duyệt và người duyệt sẽ thấy những thông tin gì.

### Cảm nhận

Nếu nhận lại ticket vào đầu ca, em sẽ mở phần bàn giao trước. Em muốn thấy yêu cầu ban đầu, agent đã chạy những kiểm tra nào và em cần bắt đầu ở đâu. Trong ba phần đó, em để ý nhất đến kết quả kiểm tra vì một dòng ghi chú có thể nghe rất hợp lý dù thao tác kiểm tra vẫn chưa đầy đủ.

Buổi này cho em một cách cụ thể để xem agent có giúp được nhóm hay không. Em muốn thử với một ticket bình thường và một ticket mà agent xử lý tới giữa chừng thì bị vướng, sau đó đọc lại cả hai phần bàn giao như người vào ca sau. Nếu vẫn nhìn ra được bước tiếp theo ở cả hai trường hợp, agent đã tiết kiệm cho em thời gian.

### Nguồn tham khảo

- [Recap của CMC Global Careers trong mục cập nhật trên LinkedIn](https://jp.linkedin.com/company/cmc-global-careers#:~:text=THE%20THINKING%20BEHIND%20BUILDING%20THE%20BOT)

---

![Đã Check in tại sự kiện](/images/4-EventParticipated/4.1-Event1/check-in.png)

_Đã Check in tại sự kiện_
