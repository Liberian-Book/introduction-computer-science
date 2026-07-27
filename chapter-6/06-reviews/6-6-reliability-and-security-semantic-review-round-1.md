# Báo cáo Audit & Yêu cầu QA (QA Request) - 6-6-reliability-and-security

- Sách: **introduction-computer-science**
- Chương: **Chương 6**
- File tương ứng: `6-6-reliability-and-security.html`

## Bảng Tổng Hợp Lỗi Dùng Từ & Đề Xuất Sửa (QA Request Table)

| ID | Thẻ Gốc | Bản dịch hiện tại | Phản biện | Đề xuất sửa | Phản hồi | Trạng thái |
|---|---|---|---|---|---|---|
| S-01 | `Remember that we consider an OS to be reliable if it delivers service without er` | `Hãy nhớ rằng chúng ta coi một hệ điều hành là đáng tin cậy nếu nó cung cấp dịch` | Dịch thuật không nhất quán về thuật ngữ 'reliability' và 'stabil'. Thuật ngữ 'reliability' không được dịch sang tiếng Việt, và 'stabil' bị cắt ngắn. | `Thay thế 'reliability' bằng 'độ tin cậy' và 'stabil' bằng 'ổn định'.` | Auto-fixed | Pending Dev |
| S-02 | `The general mechanism that is used throughout the OS for all resources that need` | `Cơ chế mechanism chung được sử dụng trong toàn bộ hệ điều hành cho tất cả các tà` | Sử dụng từ 'mechanism' không cần thiết trong ngữ cảnh này, và câu bị cắt ngắn. | `Bỏ từ 'mechanism' và hoàn thiện câu: 'Cơ chế chung được sử dụng trong toàn bộ hệ` | Auto-fixed | Pending Dev |
| S-03 | `There are three aspects to a protection mechanism: authentication, authorization` | `Có ba khía cạnh của một cơ chế bảo vệ: authentication, authorization, và access` | Thuật ngữ 'authentication', 'authorization', và 'access enforcement' không được dịch sang tiếng Việt, gây khó hiểu cho người đọc. | `Dịch các thuật ngữ này sang tiếng Việt: 'xác thực', 'ủy quyền', và 'thực thi quy` | Auto-fixed | Pending Dev |
| S-04 | `Figure  6.36          The first step of the protection mechanism is authenticati` | `Quá trình process kiểm tra xem thông tin xác thực của người dùng có khớp với thô` | Sử dụng từ 'process' không cần thiết và câu bị cắt ngắn. | `Bỏ từ 'process' và hoàn thiện câu: 'Quá trình kiểm tra xem thông tin xác thực củ` | Auto-fixed | Pending Dev |
| S-05 | `An alternate form of authentication involves using a badge or key. The badge is` | `Một hình thức xác thực khác là xác thực hai yếu tố, liên quan đến hai yếu tố: hệ` | Câu dịch không đúng với nội dung gốc, đã bị nhầm lẫn với nội dung về xác thực hai yếu tố. | `Dịch đúng nội dung: 'Một hình thức xác thực thay thế liên quan đến việc sử dụng` | Auto-fixed | Pending Dev |
| S-06 | `In two-factor authentication, an attacker must have both your password and cell` | `Mỗi khi một người dùng cần đăng nhập từ một trình duyệt khác hoặc máy khác, xác` | Câu dịch không đúng với nội dung gốc, đã bị nhầm lẫn với nội dung về việc sử dụng xác thực hai yếu tố. | `Dịch đúng nội dung: 'Trong xác thực hai yếu tố, một kẻ tấn công phải có cả mật k` | Auto-fixed | Pending Dev |
