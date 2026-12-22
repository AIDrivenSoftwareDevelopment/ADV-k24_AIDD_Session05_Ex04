# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra thư mục `.agents/rules/conventions.md` trong `ex04/app` và đối chiếu với `src/MyBookings.jsx`, giải thích vì sao quy ước không tự áp dụng ở hội thoại mới rồi sửa file quy ước để luôn nạp ở mọi hội thoại. | Chỉ ra 3 điểm lệch trên `MyBookings.jsx` (ngày ISO, giờ dùng dấu `-`, hủy dùng `window.confirm()`) và nguyên nhân `.agents/rules/conventions.md` thiếu YAML frontmatter `trigger: always_on`; thêm frontmatter `trigger: always_on` vào đầu file. | Đọc trực tiếp `.agents/rules/conventions.md`, kiểm đúng cú pháp YAML frontmatter `trigger: always_on` theo tài liệu Workspace Rules của Antigravity và Lesson 02. |
| 2 | (Hội thoại mới) Bạn đang thấy các quy tắc giao diện nào của dự án này? Liệt kê ngắn gọn. | Liệt kê đúng cả 4 quy tắc từ `.agents/rules/conventions.md` (`#b3121b` & bo góc `8px`, ngày `Thứ Hai, 14/12` & giờ `09:00–10:00`, thẻ không dùng bảng, xác nhận hủy trên thẻ bằng nút `"Chắc chắn hủy"` không dùng `confirm()`). | Đối chiếu từng dòng câu trả lời với `.agents/rules/conventions.md` thấy khớp 4/4 mà không cần nhắc hay dán lại quy ước. |
| 3 | (Cùng hội thoại mới) Sửa màn "Lịch của tôi" trong `src/MyBookings.jsx` cho đúng toàn bộ quy ước giao diện của dự án. Chỉ sửa `src/MyBookings.jsx`, chạy build để kiểm tra. | Cập nhật `src/MyBookings.jsx`: thêm `formatDate` định dạng `Thứ Hai, 14/12`, đổi ký tự nối giờ sang en-dash `–`, bỏ `window.confirm()` và thay bằng xác nhận inline `"Chắc chắn hủy"` / `"Giữ lại"`. | Chạy `npm run build` (thành công), chạy `npm run server` + `npm run dev` ở `http://localhost:5190`, kiểm tra DOM/CSS, bấm thử `"Hủy lịch"` -> `"Chắc chắn hủy"`, kiểm `npm run show:bookings` và lưu 4 ảnh vào `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi áp dụng `trigger: always_on` và giới hạn phạm vi chỉ sửa `src/MyBookings.jsx`.
- Phát hiện bằng cách nào: Đã kiểm tra `git diff` xác nhận chỉ đổi `.agents/rules/conventions.md` và `src/MyBookings.jsx` (không tự ý thêm tính năng thừa như đổi giờ vì `server/index.js` của `ex04/app` chưa có API `/reschedule`), kiểm tra thực tế trên trình duyệt cả 4 quy tắc (`#b3121b`, `8px`, `Thứ Hai, 14/12 · 09:00–10:00`, không có `<table>`, xác nhận inline `"Chắc chắn hủy"` / `"Giữ lại"`).
- Đã xử lý và kiểm lại ra sao: Chạy `npm run build` đạt và kiểm tra hủy lịch thật cập nhật `cancelled_at` trong `server/data.db` qua `npm run show:bookings`.
