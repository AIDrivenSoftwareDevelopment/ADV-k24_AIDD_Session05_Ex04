# Bài 04 — File quy ước có mà như không (`ex04/app`)

## 1. Bảng đối chiếu màn hình "Lịch của tôi" với `.agents/rules/conventions.md`

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (theo `conventions.md`) | Bằng chứng |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Dạng ngày | `2026-12-14` và `2026-12-15` (định dạng ISO `YYYY-MM-DD`) | `Thứ Hai, 14/12` và `Thứ Ba, 15/12` | `evidence/01-before-my-bookings.png`, `src/MyBookings.jsx` dòng 74 (`{booking.date}`) |
| 2 | Dạng giờ | `09:00 - 10:00` và `14:00 - 15:30` (dấu gạch nối `-` có khoảng trắng hai bên) | `09:00–10:00` và `14:00–15:30` (dấu en-dash `–` không khoảng trắng) | `evidence/01-before-my-bookings.png`, `src/MyBookings.jsx` dòng 74 (`{booking.startTime} - {booking.endTime}`) |
| 3 | Xác nhận hủy lịch | Bấm "Hủy lịch" gọi `window.confirm('Bạn có muốn hủy lịch này?')` (hộp thoại trình duyệt) | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm `"Giữ lại"`), không dùng `confirm()` | `src/MyBookings.jsx` dòng 33 (`window.confirm`) |
| 4 | Bố cục danh sách | Hiển thị bằng danh sách thẻ (`div.booking-list > article.booking-card`), không dùng `<table>` | Hiển thị bằng thẻ, không dùng bảng | `evidence/01-before-my-bookings.png`, kiểm DOM `hasTable: false, cardCount: 2` |
| 5 | Màu chính & bo góc nút | `--primary: #b3121b`, `button { border-radius: 8px; }` | Màu chính `#b3121b`, nút bo góc `8px` | `src/styles.css` dòng 2 và 47, `getComputedStyle` xác nhận `#b3121b` và `8px` |

## 2. Nguyên nhân gốc và cách sửa file quy ước

- **Nguyên nhân:** Tệp `.agents/rules/conventions.md` ban đầu chỉ chứa nội dung Markdown thuần, **thiếu khối YAML frontmatter khai báo `trigger: always_on`**. Theo tài liệu Workspace Rules của Antigravity (Lesson 02), các tệp trong `.agents/rules/*.md` chỉ được nạp tự động vào **mọi** hội thoại khi khai báo `trigger: always_on`. Khi thiếu trường này, quy ước không được áp dụng mặc định ở hội thoại mới nên agent đã dựng màn "Lịch của tôi" theo thói quen chung (in ngày ISO, dùng dấu `-`, dùng `window.confirm()`).
- **Cách đã sửa:** Thêm khối frontmatter ở đầu `.agents/rules/conventions.md`:

```markdown
---
trigger: always_on
---
```

## 3. Kiểm chứng ở hội thoại mới

1. **Hỏi agent đang thấy quy tắc nào (không dán lại nội dung tệp):**
   - Agent báo đã tự động nạp tệp `.agents/rules/conventions.md` với 4 quy tắc:
     1. Màu chính `#b3121b`, nút bo góc `8px`.
     2. Ngày hiển thị dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`.
     3. Danh sách hiển thị bằng thẻ, không dùng bảng.
     4. Hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()`.
2. **Giao sửa màn "Lịch của tôi" mà không dán lại quy ước:**
   - Agent bổ sung hàm `formatDate(isoDate)` trong `src/MyBookings.jsx`, đổi định dạng giờ thành `{booking.startTime}–{booking.endTime}`, bỏ `window.confirm()`, thêm trạng thái `confirmingId` để hiện nút `"Chắc chắn hủy"` và `"Giữ lại"` ngay trên thẻ.

## 4. Kết quả kiểm lại sau khi sửa

- `npm run build` thành công không lỗi (`31 modules transformed`).
- Trên `http://localhost:5190` -> tab **Lịch của tôi**:
  - Thẻ 1 hiển thị: `Họp nhóm tuần` / `Phòng Sen` / `Thứ Hai, 14/12 · 09:00–10:00` (`evidence/02-after-my-bookings.png`).
  - Thẻ 2 hiển thị: `Demo cho khách` / `Phòng Mai` / `Thứ Ba, 15/12 · 14:00–15:30`.
  - Kiểm CSS/DOM: `--primary: #b3121b`, `borderRadius: 8px`, `hasTable: false`, `cardCount: 2`.
  - Bấm `"Hủy lịch"` ở thẻ 1 -> hiển thị ngay trên thẻ 2 nút `"Chắc chắn hủy"` và `"Giữ lại"`, không bật hộp thoại `confirm()` (`evidence/03-after-inline-confirm.png`).
  - Bấm `"Chắc chắn hủy"` -> lịch `id=1` biến mất khỏi danh sách (`evidence/04-after-cancel-done.png`) và trong SQLite `npm run show:bookings` ghi nhận `cancelled_at` cho `id=1`.
