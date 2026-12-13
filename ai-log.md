# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Triển khai chức năng hủy lịch đặt phòng (soft delete qua `cancelled_at`, API `PATCH /api/bookings/:id/cancel`, lọc lịch đã hủy và cho phép đặt lại khung giờ đã hủy) và cập nhật `AGENTS.md` v2.0. | Agent cập nhật `server/db.js`, `server/index.js`, `src/MyBookings.jsx` và viết `app/AGENTS.md` v2.0 (221 dòng). | Chạy `npm run show:bookings`, gọi `GET /api/bookings?owner=Nam`, `PATCH /api/bookings/2/cancel`, `POST /api/bookings` để kiểm tra soft delete, mã `404` khi hủy lại, và đặt lại cùng khung giờ. |
| 2 | Sửa lại bài theo lời nhận xét: rút gọn `AGENTS.md` v2.0 cho ngắn gọn, bổ sung `ai-log.md`, thư mục `evidence/` chứa ảnh minh chứng, bảng phân tích quy ước cũ và lời giải thích cá nhân. | Agent rút gọn `app/AGENTS.md` xuống còn 45 dòng giữ nguyên các quy tắc kiểm được, tạo `ai-log.md`, tạo `README.md` gồm bảng phân tích quy ước cũ + lời giải thích cá nhân, và chạy kiểm tra lại API/DB + build. | Đọc lại `app/AGENTS.md`, chạy `npm run build` (pass), test lại toàn bộ luồng `GET` → `PATCH /cancel` → `PATCH /cancel` (404) → `POST` đặt lại khung giờ → `npm run show:bookings`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở lần giao đầu tiên, agent viết `app/AGENTS.md` quá dài (221 dòng, lặp lại nhiều bảng và lệnh curl chi tiết không cần thiết) và bỏ sót hoàn toàn các sản phẩm bàn giao ngoài mã nguồn (`ai-log.md`, thư mục `evidence/` chứa ảnh minh chứng, bảng phân tích quy ước cũ và lời giải thích cá nhân).
- Phát hiện bằng cách nào: Đối chiếu lại với yêu cầu đề bài và nhận xét chấm bài; kiểm tra thư mục `ex02/` chỉ thấy thư mục `app/`, chưa có `ai-log.md`, `evidence/` và phần phân tích/giải thích.
- Đã xử lý và kiểm lại ra sao:
  1. Rút gọn `app/AGENTS.md` v2.0 từ 221 dòng xuống 45 dòng, chỉ giữ các quy tắc cụ thể, kiểm chứng được (stack, SQL parameterized, 4 quy tắc nghiệp vụ, API contract, quy tắc UI xác nhận 2 bước, lệnh kiểm tra nhanh).
  2. Bổ sung `ex02/ai-log.md` theo đúng mẫu `templates/ai-log.md`.
  3. Bổ sung `ex02/README.md` với bảng phân tích quy ước cũ và lời giải thích cá nhân.
  4. Kiểm tra lại toàn bộ API (`GET /api/bookings?owner=Nam`, `PATCH /api/bookings/2/cancel` trả `200`, hủy lần 2 trả `404`, `POST /api/bookings` đặt lại khung giờ trả `201`), `npm run show:bookings` (dòng ID=2 có `cancelled_at` ISO UTC, dòng ID=4 được tạo mới với `cancelled_at = null`), và `npm run build` thành công.
