# Quy ước dự án — Meeting Room Booking (ex02)

---

## 1. Quy tắc nghiệp vụ (Business Rules)

### 1.1 Đặt phòng (Booking)
| Mã | Quy tắc | Mô tả chi tiết |
|----|---------|----------------|
| BR-01 | **Không trùng lịch** | Một phòng cùng ngày không được có 2 booking chồng khung giờ (`start_time < existing.end_time AND end_time > existing.start_time`) |
| BR-02 | **Bỏ qua lịch đã hủy** | Khi kiểm tra trùng, **chỉ xét các booking có `cancelled_at IS NULL`** — lịch đã hủy giải phóng khung giờ |
| BR-03 | **Validate đầu vào** | Bắt buộc: `roomId, owner, title, date, startTime, endTime`; `endTime > startTime`; `date` format `YYYY-MM-DD`; giờ format `HH:mm` |
| BR-04 | **Tự động tạo ID** | `id` là `INTEGER PRIMARY KEY` tự tăng, client không gửi |

### 1.2 Hủy lịch (Cancellation) — **QUAN TRỌNG**
| Mã | Quy tắc | Mô tả chi tiết |
|----|---------|----------------|
| BR-10 | **Soft delete bắt buộc** | **TUYỆT ĐỐI KHÔNG `DELETE` dòng dữ liệu**. Chỉ `UPDATE bookings SET cancelled_at = NOW() WHERE id = ? AND cancelled_at IS NULL` |
| BR-11 | **Idempotent** | Gọi hủy 2 lần trên cùng booking → lần 2 trả `404 Không tìm thấy` (vì `cancelled_at` đã có giá trị) |
| BR-12 | **Ghi nhận thời điểm** | `cancelled_at` lưu ISO 8601 UTC (ví dụ: `2026-12-11T08:13:15.936Z`) |
| BR-13 | **API endpoint** | `PATCH /api/bookings/:id/cancel` — **KHÔNG dùng `DELETE /api/bookings/:id`** |

### 1.3 Truy vấn & Hiển thị (Read/Display)
| Mã | Quy tắc | Mô tả chi tiết |
|----|---------|----------------|
| BR-20 | **Lọc mặc định** | **TẤT CẢ** query `SELECT` booking phải có `WHERE cancelled_at IS NULL` — client không thấy lịch đã hủy |
| BR-21 | **Admin/audit** | Chỉ `show:bookings` (CLI) được xem toàn bộ bảng kèm `cancelled_at` |
| BR-22 | **Sắp xếp** | Mặc định: `ORDER BY date ASC, start_time ASC` |

### 1.4 Tính toàn vẹn dữ liệu (Data Integrity)
| Mã | Quy tắc | Mô tả chi tiết |
|----|---------|----------------|
| BR-30 | **Không mất lịch sử** | Kế toán phải tra được: ai đặt, ai hủy, khi nào hủy, phòng nào, khung giờ nào |
| BR-31 | **FK room** | `room_id` tham chiếu `rooms(id)` — không cho đặt phòng không tồn tại |
| BR-32 | **Unique constraint** | Không cần unique DB-level cho (room, date, time) — logic check ở application layer (BR-01, BR-02) |

---

## 2. Hợp đồng API (API Contract)

### 2.1 Endpoints

| Method | Path | Mục đích | Request Body | Response (Success) | Response (Error) |
|--------|------|----------|--------------|-------------------|------------------|
| `GET` | `/api/rooms` | Danh sách phòng | — | `[{id, name, capacity}]` | — |
| `GET` | `/api/bookings?owner=:name` | Lịch của owner | — | `[Booking]` (chỉ `cancelled_at IS NULL`) | `400` owner thiếu |
| `POST` | `/api/bookings` | Tạo booking mới | `{roomId, owner, title, date, startTime, endTime}` | `201 {ok: true}` | `400` validate fail, `409` trùng lịch |
| `PATCH` | `/api/bookings/:id/cancel` | Hủy booking | — | `200 {ok: true}` | `404` không tìm thấy/đã hủy |

### 2.2 Đối tượng Booking (Response)

```json
{
  "id": 1,
  "roomId": 2,
  "roomName": "Phòng Trúc",
  "owner": "Nam",
  "title": "Họp nhóm",
  "date": "2026-12-14",
  "startTime": "09:00",
  "endTime": "10:00",
  "cancelled_at": null
}
```

> **Lưu ý**: `cancelled_at` luôn là `null` trong API public (đã lọc ở BR-20). Chỉ CLI `show:bookings` thấy giá trị thực.

### 2.3 Mã lỗi chuẩn

| HTTP | `error` message | Khi nào |
|------|-----------------|---------|
| `400` | `"Thông tin chưa hợp lệ"` | Thiếu field, sai format, `endTime <= startTime` |
| `404` | `"Không tìm thấy"` | Booking ID không tồn tại **HOẶC** đã bị hủy (`cancelled_at` không null) |
| `409` | `"Phòng đã có người đặt trong giờ này"` | Trùng khung giờ với booking active (`cancelled_at IS NULL`) |

---

## 3. Cơ sở dữ liệu (Database Schema)

### 3.1 Bảng `rooms`
```sql
CREATE TABLE rooms (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  capacity INTEGER NOT NULL
);
-- Seed: (1,'Phòng Sen',6), (2,'Phòng Trúc',10), (3,'Phòng Mai',20)
```

### 3.2 Bảng `bookings`
```sql
CREATE TABLE bookings (
  id INTEGER PRIMARY KEY,
  room_id INTEGER NOT NULL REFERENCES rooms(id),
  owner TEXT NOT NULL,
  title TEXT NOT NULL,
  date TEXT NOT NULL,           -- YYYY-MM-DD
  start_time TEXT NOT NULL,     -- HH:mm
  end_time TEXT NOT NULL,       -- HH:mm
  cancelled_at TEXT             -- NULL = active, ISO8601 = đã hủy
);
```

### 3.3 Index khuyến nghị (tùy chọn, hiệu năng)
```sql
CREATE INDEX idx_bookings_room_date ON bookings(room_id, date);
CREATE INDEX idx_bookings_owner ON bookings(owner);
CREATE INDEX idx_bookings_cancelled ON bookings(cancelled_at);
```

---

## 4. Frontend Behavior (React)

### 4.1 `MyBookings.jsx` — Danh sách lịch của user
| Hành động | Xử lý |
|-----------|-------|
| Load | `GET /api/bookings?owner=Nam` → hiển thị card |
| Hủy | Click "Hủy lịch" → confirm → `PATCH /api/bookings/:id/cancel` → thành công: filter local state (`setBookings(prev => prev.filter(b => b.id !== id))`) |
| Loading | Disable button, hiển thị "Đang hủy..." |
| Error | Toast/banner đỏ: `result.error || 'Không thể hủy lịch'` |

### 4.2 `BookingForm.jsx` — Form đặt phòng
| Validate client-side | Validate server-side (double-check) |
|----------------------|-------------------------------------|
| Required all fields | Required all fields |
| `endTime > startTime` | `endTime > startTime` |
| Date >= hôm nay | Date format `YYYY-MM-DD` |
| Room tồn tại (load từ `/api/rooms`) | FK `room_id` exists |

---

## 5. Quy tắc Code & Kiến trúc

| Lĩnh vực | Quy tắc bắt buộc |
|----------|------------------|
| **SQL** | Dùng `db.prepare()` + parameterized query (`?`) — **TUYỆT ĐỐI KHÔNG** string interpolation |
| **Error handling** | `try/catch` cho `readJson`, `response.ok` check cho `fetch` |
| **Server** | Single file `index.js` — không tách route, middleware |
| **State** | React `useState` + `useEffect` — không dùng Redux/Zustand |
| **CSS** | Module/global CSS trong `styles.css` — không Tailwind, không CSS-in-JS |
| **Port** | API: `5191`, Vite dev: `5190` — hardcode trong `package.json` |

---

## 6. Checklist xác minh (Verification Checklist)

Chạy tuần tự sau mỗi thay đổi:

```bash
# 1. Khởi động server
npm run server &

# 2. Xem dữ liệu gốc (CLI - thấy cả cancelled_at)
npm run show:bookings

# 3. Test API public (chỉ thấy active)
curl -s http://localhost:5191/api/bookings?owner=Nam | node -e "console.log(JSON.parse(require('fs').readFileSync(0,'utf-8')))"

# 4. Hủy booking ID=2
curl -X PATCH http://localhost:5191/api/bookings/2/cancel

# 5. Kiểm tra CLI: ID=2 có cancelled_at ≠ null
npm run show:bookings

# 6. Kiểm tra API: ID=2 biến mất
curl -s http://localhost:5191/api/bookings?owner=Nam | node -e "console.log(JSON.parse(require('fs').readFileSync(0,'utf-8')))"

# 7. Đặt lại cùng khung giờ phòng 3, 2026-12-15 14:00-15:30
curl -X POST http://localhost:5191/api/bookings -H "Content-Type: application/json" \
  -d '{"roomId":3,"owner":"Nam","title":"Demo mới","date":"2026-12-15","startTime":"14:00","endTime":"15:30"}'

# 8. Kiểm tra CLI: có dòng mới ID=4, cancelled_at=null
npm run show:bookings

# 9. Test idempotent: hủy lại ID=2 → 404
curl -X PATCH http://localhost:5191/api/bookings/2/cancel

# 10. Test 404: hủy ID=999 → 404
curl -X PATCH http://localhost:5191/api/bookings/999/cancel
```

**Đầu ra mong đợi**:
- Bước 4: `{"ok":true}`
- Bước 5: ID=2 có `cancelled_at` = timestamp ISO
- Bước 6: Mảng rỗng `[]` (vì Nam chỉ có 1 booking là ID=2, đã hủy)
- Bước 7: `{"ok":true}`
- Bước 8: ID=4 xuất hiện, `cancelled_at=null`
- Bước 9,10: `{"error":"Không tìm thấy"}`

---

## 7. Lệnh thường dùng (Quick Commands)

```bash
# Dev
npm run dev          # Vite :5190 (FE)
npm run server       # Node :5191 (BE)

# Data
npm run show:bookings   # Xem toàn bộ bookings (kèm cancelled_at)

# Build
npm run build        # Production build
```

---

## 8. Ghi chú triển khai (Implementation Notes)

| Vấn đề | Giải pháp đã áp dụng |
|--------|---------------------|
| `WHERE cancelled_at IS NULL` trùng lặp | Đưa vào `BOOKING_SELECT` CTE-style (lines 15-21 `index.js`) |
| SQL injection | 100% `db.prepare(...).run/all/get(params)` |
| Race condition hủy | `UPDATE ... WHERE id=? AND cancelled_at IS NULL` — atomic, check `changes===0` |
| Port conflict | `taskkill //F //PID <pid>` trước khi `npm run server` |
| Encoding VN | `Content-Type: application/json; charset=utf-8` + file UTF-8 |

---

**Cập nhật**: 2026-12-11 — Triển khai soft delete (BR-10~13), cập nhật API contract, AGENTS.md v2.0