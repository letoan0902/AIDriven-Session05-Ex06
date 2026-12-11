# Kết quả kiểm thử — Đổi giờ = hủy lịch cũ + tạo lịch mới

Môi trường: Windows, Node v26.4.0, server chạy bằng Node thuần (`PORT=5206 node server/index.js`),
không `npm install`.

## Bảng kết quả

| STT | Hạng mục | Trước khi sửa | Sau khi sửa | Cách kiểm |
|---|---|---|---|---|
| 1 | Số dòng sau khi đổi giờ | Không tăng (sửa tại chỗ) | Thêm một dòng | show:bookings trước/sau |
| 2 | Lịch 09:00 cũ sau khi đổi giờ | Bị mất (ghi đè) | Vẫn còn, đánh dấu `cancelled_at` | show:bookings sau |
| 3 | Đổi giờ hợp lệ (#1 → 10:30–11:30) | — | HTTP 200, trả về booking mới | curl PATCH reschedule |
| 4 | Đổi giờ trùng giờ cùng phòng/ngày | — | HTTP 409, dữ liệu giữ nguyên | curl PATCH reschedule |

## Bằng chứng (output thật)

### A. show-bookings TRƯỚC khi đổi giờ — 3 dòng

```
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬──────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼──────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ null         │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null         │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null         │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴──────────────┘
```

Tổng: **3 dòng**.

### B. Đổi giờ lịch #1 (09:00–10:00 → 10:30–11:30) → HTTP 200

```
curl -s -X PATCH http://localhost:5206/api/bookings/1/reschedule \
  -H "content-type: application/json" \
  -d '{"startTime":"10:30","endTime":"11:30"}'

HTTP 200
{"ok":true,"booking":{"id":4,"roomId":1,"roomName":"Phòng Sen","owner":"Nam","title":"Họp nhóm tuần","date":"2026-12-14","startTime":"10:30","endTime":"11:30"}}
```

### C. show-bookings SAU khi đổi giờ — 4 dòng (tăng đúng 1)

```
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ '2026-12-11T02:53:15.397Z' │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '10:30'    │ '11:30'  │ null                       │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

Tổng: **4 dòng** (3 → 4, tăng đúng 1).
- Dòng id=1 (lịch 09:00–10:00 cũ) **vẫn còn**, được đánh dấu `cancelled_at` → không mất lịch sử.
- Dòng id=4 là lịch mới 10:30–11:30, còn hiệu lực (`cancelled_at = null`).

Đây chính là điểm khác so với bug cũ (UPDATE tại chỗ không làm tăng số dòng và làm mất slot 09:00).

### D. Trường hợp trùng giờ → HTTP 409, dữ liệu giữ nguyên

Tạo trước một lịch cùng phòng/ngày để dựng xung đột:

```
curl -s -X POST http://localhost:5206/api/bookings \
  -H "content-type: application/json" \
  -d '{"roomId":1,"owner":"Nam","title":"Họp chiều","date":"2026-12-14","startTime":"14:00","endTime":"15:00"}'

HTTP 201
{"ok":true}
```

Đổi giờ lịch #4 (room 1, 2026-12-14) sang 14:30–15:30 (đè lên lịch 14:00–15:00 vừa tạo):

```
curl -s -X PATCH http://localhost:5206/api/bookings/4/reschedule \
  -H "content-type: application/json" \
  -d '{"startTime":"14:30","endTime":"15:30"}'

HTTP 409
{"error":"Phòng đã có người đặt trong giờ này"}
```

show-bookings sau lần thử trùng giờ — lịch #4 **vẫn 10:30–11:30, còn hiệu lực**,
không có dòng mới nào sinh ra từ lần thử 409 (id=5 là lịch dựng xung đột ở bước POST):

```
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ '2026-12-11T02:53:15.397Z' │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '10:30'    │ '11:30'  │ null                       │
│ 4       │ 5  │ 1       │ 'Nam' │ 'Họp chiều'      │ '2026-12-14' │ '14:00'    │ '15:00'  │ null                       │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

(Chú thích: trên console Windows chữ "Họp chiều" có thể hiển thị lệch font, nhưng giá trị lưu trong DB là đúng UTF-8.)

### E. Dọn dẹp

Đã dừng server và xóa `server/data.db` để trả về trạng thái sạch.
