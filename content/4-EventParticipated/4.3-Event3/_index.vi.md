---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: Buổi MEET UP

Buổi meetup tháng 10 bắt đầu với demo phỏng vấn qua điện thoại bằng tiếng Việt, sau đó chuyển sang chia sẻ tài nguyên AWS, rà soát bảo mật và quản lý ngữ cảnh cho agent.

### Thông tin sự kiện

| Mục          | Thông tin                                         |
| ------------ | ------------------------------------------------- |
| Ngày tổ chức | 24/10/2026                                        |
| Thời gian    | 09:00–12:00 (UTC+7)                               |
| Địa điểm     | Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh |
| Vai trò      | Người tham dự                                     |

### Mục tiêu sự kiện

- Theo dõi luồng Voice AI tiếng Việt từ lúc nhận âm thanh đến khi phản hồi và lưu lại nội dung phỏng vấn.
- Tìm hiểu cách các tài khoản AWS dùng chung tài nguyên mạng và vị trí của bước rà bảo mật trong quá trình phát triển.
- Xem cách AgentCore và Kiro Crew xử lý phiên làm việc, bộ nhớ, ngữ cảnh và quyền của agent.

### Diễn giả

- **Kiệt Trần** – AI Engineer tại Revve AI.
- **Long Huỳnh** – DevSecOps tại Styl Solution.
- **Thịnh Nguyễn** – Styl Solution.
- **Xuân An** – Leader AWS Student Builder Group HCMUTE.
- **Khoa Kiều** – Tech Lead tại ACB.
- **Nghi Danh** – AWS Community Builder.

### Ghi chép theo từng phiên

#### 1. Cuộc phỏng vấn qua điện thoại bằng tiếng Việt

Trong demo, agent gọi một ứng viên để phỏng vấn ngắn cho vị trí Cloud Engineer. Agent hỏi về kinh nghiệm, chuyển qua câu hỏi kỹ thuật, dành thời gian cho ứng viên hỏi rồi trả ra bản chép lời, tóm tắt và điểm. Em có thể nhìn lại nội dung cuộc gọi sau khi nó kết thúc nhờ phần kết quả này.

Luồng xử lý có ba bước. Hệ thống chuyển âm thanh thành văn bản, dùng mô hình ngôn ngữ để chọn câu trả lời rồi đọc lại thành tiếng. Khi người gọi ngắt lời hoặc đợi phản hồi, họ có thể nhận ra ngay độ trễ của các bước. Nếu bản chép lời sai, câu hỏi tiếp theo và bản tóm tắt cũng có thể bị ảnh hưởng.

#### 2. Dùng chung tài nguyên mạng giữa các tài khoản AWS

Phần AWS Resource Access Manager lấy subnet, Transit Gateway và quy tắc Resolver làm ví dụ chia sẻ tài nguyên. Một tài khoản đứng tên và quản lý tài nguyên, các nhóm ở tài khoản khác có thể dùng phần được chia sẻ cho công việc của mình. Em ghi lại hai câu cần hỏi khi xem cấu hình là ai sở hữu tài nguyên và tài khoản dùng chung đang có quyền gì.

#### 3. Rà thay đổi và kiểm tra sau khi sửa

Phần Security Agent cho thấy góp ý về bảo mật có thể xuất hiện ngay lúc review mã và cấu hình hạ tầng. Buổi chia sẻ cũng nhắc đến việc kiểm tra ở môi trường dành riêng cho thử nghiệm. Điều em ghi lại là nên nối được phát hiện ban đầu, phần sửa và kết quả kiểm tra lại với đúng thay đổi đang được review.

#### 4. Giữ ngữ cảnh giữa các phiên bằng Bedrock AgentCore

Phần Runtime minh họa cách chạy riêng từng phiên. Phần Memory chia thông tin thành lịch sử của phiên đang xử lý và những gì cần lưu cho lần sau. Ví dụ có bản tóm tắt, sở thích và các thông tin liên quan có thể giúp agent tiếp tục ở một cuộc trao đổi khác.

#### 5. Xem ngữ cảnh và lượng token trong Kiro Crew

Kiro Crew có ví dụ về review code và demo lấy thông tin việc làm để dựng biểu đồ. Trong phần trao đổi, Auto Compact dùng để rút gọn ngữ cảnh. Màn hình phân tích ngữ cảnh cho biết phần nào đang dùng nhiều token. Em cũng ghi lại việc cần đặt phạm vi rõ ràng cho tài nguyên và thông tin xác thực mà agent được phép dùng.

### Bài học sau buổi meetup

- Khi xem Voice AI, theo dõi cả bước nhận giọng nói, thời gian phản hồi và bản ghi cuộc gọi.
- Với hạ tầng dùng chung, xác định ai quản lý tài nguyên và ai có quyền sử dụng trước khi cấu hình.
- Chọn thông tin đủ để tiếp tục công việc, đồng thời lưu lại kết quả kiểm tra mà người khác có thể cần xem lại.

### Cảm nhận

Phần em muốn mở lại nhất trong demo là bản chép lời cuộc phỏng vấn. Nếu agent chấm điểm thấp, bản chép lời cho em một chỗ bắt đầu để xem nó có nghe và hiểu đúng câu trả lời không. Em sẽ đọc đoạn đó trước khi nhìn vào điểm.

Phần Kiro cũng sát với việc em muốn thử. Khi agent bắt đầu lệch đề, em sẽ xem nó đang mang theo những thông tin nào và token đang dồn vào đâu. Đó là hai chỗ em có thể xem cụ thể trước khi sửa prompt.

---

![Đã Check in tại sự kiện](/images/4-EventParticipated/4.3-Event3/check-in.png)

_Đã Check in tại sự kiện_
