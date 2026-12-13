# Bài 02 — Hủy lịch đặt phòng (Soft Delete) & Cập nhật AGENTS.md v2.0

## Cấu trúc sản phẩm bàn giao
- [app/AGENTS.md](app/AGENTS.md): Quy ước dự án v2.0 (ngắn gọn, các quy tắc kiểm chứng được).
- [ai-log.md](ai-log.md): Nhật ký giao việc cho AI và ghi nhận lỗi lệch/thiếu.
- [evidence/](evidence/): Ảnh minh chứng giao diện và kết quả kiểm tra API/DB.
- Tài liệu này (`README.md`): Bảng phân tích quy ước cũ và lời giải thích cá nhân.

---

## 1. Bảng phân tích quy ước cũ (Trước khi cập nhật v2.0)

| Hạng mục | Quy ước / Trạng thái cũ | Vấn đề khi triển khai hủy lịch | Quy ước mới trong `AGENTS.md` v2.0 |
|---|---|---|---|
| **Xóa / Hủy dữ liệu** | Chưa có cột `cancelled_at`; mặc định dễ hiểu là xóa cứng (`DELETE FROM bookings WHERE id = ?`). | Mất lịch sử đặt phòng, không thể kiểm tra/đối soát ai đã đặt, ai đã hủy và hủy lúc nào. | **Soft delete bắt buộc**: Thêm `cancelled_at TEXT`; hủy bằng `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`, tuyệt đối không `DELETE`. |
| **API Endpoint** | Chỉ có `GET /api/rooms`, `GET /api/bookings`, `POST /api/bookings`; chưa có endpoint hủy. | Nếu dùng `DELETE /api/bookings/:id` dễ gây hiểu nhầm là xóa cứng tài nguyên. | Dùng `PATCH /api/bookings/:id/cancel`; trả `200 {ok: true}` khi thành công, `404` nếu không tồn tại hoặc đã hủy trước đó. |
| **Truy vấn & Kiểm tra trùng giờ** | `SELECT` và câu lệnh kiểm tra trùng lịch chưa lọc theo trạng thái hủy. | Lịch đã hủy vẫn hiện trên giao diện hoặc vẫn chặn người khác đặt lại đúng khung giờ đó (lỗi `409`). | Mọi truy vấn public (`GET /api/bookings`, check trùng trong `POST /api/bookings`) phải có `cancelled_at IS NULL`. Chỉ `npm run show:bookings` xem toàn bộ bảng. |
| **Xác nhận hủy trên UI** | Chưa có luồng hủy trên `MyBookings.jsx` (hoặc dễ dùng `window.confirm()`). | `window.confirm()` chặn luồng giao diện và không đồng bộ thiết kế thẻ. | Xác nhận 2 bước ngay trên thẻ (`"Hủy lịch"` → `"Chắc chắn hủy"` / `"Giữ lại"`), khóa nút khi đang gửi `PATCH`, xóa khỏi state khi `200`. |
| **Độ dài & Tính kiểm chứng của `AGENTS.md`** | Bản v2.0 ban đầu dài 221 dòng, nhiều bảng lặp và ví dụ thừa. | Agent khó nắm nhanh trọng tâm, tốn ngữ cảnh khi đọc lại. | Rút gọn còn ~45 dòng, giữ nguyên các quy tắc kiểm chứng được bằng lệnh `curl`, `show:bookings` và `npm run build`. |

---

## 2. Lời giải thích cá nhân

1. **Vì sao phải dùng Soft Delete (`cancelled_at`) thay vì `DELETE`?**
   Trong hệ thống đặt phòng họp, dữ liệu lịch đặt còn phục vụ đối soát và kiểm tra lịch sử (ai đã đặt phòng, khung giờ nào bị hủy, hủy vào thời điểm nào). Nếu dùng `DELETE`, mọi dấu vết bị xóa mất hoàn toàn. Lưu `cancelled_at` dạng ISO 8601 UTC vừa giữ nguyên lịch sử trong SQLite, vừa phân biệt rõ lịch đang hiệu lực (`cancelled_at IS NULL`) và lịch đã hủy (`cancelled_at IS NOT NULL`).

2. **Vì sao chọn `PATCH /api/bookings/:id/cancel` và lọc `cancelled_at IS NULL` ở cả `GET` lẫn `POST`?**
   - `PATCH .../cancel` phản ánh đúng bản chất cập nhật một phần trạng thái bản ghi thay vì xóa tài nguyên. Việc ràng buộc `WHERE id = ? AND cancelled_at IS NULL` giúp xử lý đồng thời (race condition) an toàn và trả về `404` nếu hủy lại lần hai.
   - Lọc `cancelled_at IS NULL` ở `GET /api/bookings` giúp người dùng không còn thấy lịch đã hủy, còn lọc trong câu lệnh kiểm tra trùng giờ ở `POST /api/bookings` đảm bảo khung giờ vừa hủy được giải phóng ngay để đặt lại mà không gặp lỗi `409`.

3. **Bài học khi viết `AGENTS.md` và làm việc với AI:**
   `AGENTS.md` không cần dài dòng; điều quan trọng là mỗi quy tắc phải ngắn gọn và kiểm chứng được trực tiếp (qua SQL, mã HTTP trả về, hành vi UI). Đồng thời, khi giao việc cho AI, cần đối chiếu đủ các sản phẩm bàn giao ngoài code (`ai-log.md`, `evidence/`, phân tích quy ước) chứ không chỉ kiểm tra mỗi mã nguồn chạy đúng.
