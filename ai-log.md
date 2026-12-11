# Nhật ký giao việc

Người làm: Lê Toàn — AIDD, Session 05 / Ex06 (web đặt phòng).

> Ghi chú: Antigravity GUI không dùng được trong buổi này nên mình chỉnh sửa file
> trực tiếp, nhưng vẫn bám đúng quy trình kiểm chứng (verify) của bài: chạy
> server bằng Node thuần, đổi giờ bằng curl, so số dòng trước/sau bằng
> `show-bookings.js`, và kiểm trường hợp trùng giờ.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đổi giờ phải giữ lịch sử: trong `server/index.js`, thay phần UPDATE tại chỗ của endpoint `/reschedule` bằng nghiệp vụ hủy lịch cũ (`cancelled_at`) + tạo lịch mới trong một transaction; trùng giờ cùng phòng/ngày thì báo lỗi 409, giữ nguyên. Thêm `const PORT = Number(process.env.PORT) || 5191;` và đổi `.listen(5191,` thành `.listen(PORT,`. Viết lại `docs/handoff.md` đầy đủ 6 phần." | Sửa handler `/reschedule`: chặn body/404/409 trước, rồi BEGIN → đánh dấu `cancelled_at` lịch cũ → INSERT lịch mới → COMMIT (ROLLBACK nếu lỗi), trả về `booking` mới. PORT đọc từ biến môi trường. Viết lại handoff đủ 6 phần (Mục tiêu / Đã xong / Còn lại / Quyết định đã chốt / Bước tiếp / Cách kiểm). | Chạy `PORT=5206 node server/index.js`. (1) `show-bookings` trước: 3 dòng. (2) curl PATCH đổi giờ #1 (09:00–10:00 → 10:30–11:30) → HTTP 200, booking id=4. (3) `show-bookings` sau: 4 dòng — dòng #1 có `cancelled_at`, thêm dòng #4 mới, **tăng đúng 1**. (4) Dựng lịch trùng rồi đổi giờ đè lên → HTTP 409, dữ liệu giữ nguyên. Ảnh/output lưu ở `evidence/ket-qua.md`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ làm lệch nghiệp vụ. Có một điểm cần kiểm là phần
  giao diện: lo ngại `src/MyBookings.jsx` chỉ cập nhật state cục bộ mà không gọi
  API thật.
- Phát hiện bằng cách nào: Đọc trực tiếp `saveTimeChange` trong `src/MyBookings.jsx`.
  Thấy nó đã `fetch('/api/bookings/:id/reschedule', {method:'PATCH'})` và thay lịch
  cũ trong danh sách bằng `result.booking` trả về → đúng như yêu cầu, nên giữ nguyên,
  không sửa thừa.
- Đã xử lý và kiểm lại ra sao: Phía server, kiểm kỹ nhánh 409 để chắc chắn
  transaction **chưa** chạy khi trùng giờ (kiểm tra clash nằm trước `BEGIN`): sau
  lần thử 409, `show-bookings` cho thấy lịch #4 vẫn 10:30–11:30 còn hiệu lực và
  không sinh dòng mới nào → đúng "giữ nguyên". Cuối cùng dừng server và xóa
  `server/data.db` để trả lại trạng thái sạch.
