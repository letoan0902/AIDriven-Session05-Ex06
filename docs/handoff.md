# Bàn giao — Chức năng đổi giờ đặt phòng

## 1. Mục tiêu

Cho phép lễ tân / người dùng đổi giờ một lịch đã đặt mà **không làm mất lịch sử**.
Yêu cầu nghiệp vụ: khi đổi giờ phải giữ lại được lịch cũ (để sau này còn tra
"lịch 09:00 hôm đó đâu rồi?"), đồng thời không cho đặt trùng giờ trong cùng
một phòng, cùng một ngày.

## 2. Đã xong

- Endpoint `PATCH /api/bookings/:id/reschedule` trong `server/index.js` đã được
  viết lại theo đúng nghiệp vụ: **hủy lịch cũ + tạo lịch mới** trong một
  transaction (BEGIN / COMMIT / ROLLBACK), không còn sửa dòng cũ tại chỗ.
- Port của server được cấu hình qua biến môi trường: `const PORT = Number(process.env.PORT) || 5191;`
  nên có thể chạy song song ở cổng khác để kiểm thử (ví dụ `PORT=5206`).
- Giao diện `src/MyBookings.jsx` đã gọi đúng endpoint `/api/bookings/:id/reschedule`
  và thay thế lịch cũ trong danh sách bằng `result.booking` trả về, nên giữ nguyên.
- Đã kiểm thử (xem `evidence/ket-qua.md`):
  - Đổi giờ lịch #1 (09:00–10:00 → 10:30–11:30): trả về **200**, tạo dòng mới,
    dòng cũ được đánh dấu `cancelled_at`, **số dòng tăng đúng 1**.
  - Trường hợp đặt trùng giờ cùng phòng/ngày: trả về **409**, dữ liệu giữ nguyên
    (không hủy lịch cũ, không tạo dòng mới).

## 3. Còn lại

- Chưa có màn hình / API để xem lại các lịch đã bị hủy (lịch sử `cancelled_at`).
  Hiện danh sách `GET /api/bookings` chỉ trả về lịch còn hiệu lực (`cancelled_at IS NULL`).
- Chưa có kiểm thử tự động (test runner); hiện mới kiểm bằng curl + `show-bookings.js`.

## 4. Quyết định đã chốt

- **Đổi giờ = hủy lịch cũ (đặt `cancelled_at`) + tạo lịch mới.** Không sửa
  (UPDATE) trực tiếp dòng cũ, để không mất lịch sử.
- Nếu giờ mới trùng với một lịch khác còn hiệu lực trong cùng phòng + cùng ngày
  thì **báo lỗi 409 và giữ nguyên** (không hủy lịch cũ, không tạo lịch mới).
- Thao tác hủy-cũ + tạo-mới chạy trong **một transaction** để không bao giờ rơi
  vào trạng thái dở dang (mất lịch cũ mà chưa có lịch mới).

## 5. Bước tiếp

- Thêm endpoint / màn hình tra cứu lịch đã hủy (lọc theo `cancelled_at IS NOT NULL`)
  để lễ tân xem lại được lịch 09:00 cũ.
- Cân nhắc liên kết lịch mới với lịch cũ (ví dụ cột `rescheduled_from`) để truy
  vết chuỗi đổi giờ.
- Bổ sung bộ test tự động cho 3 nhánh: đổi giờ thành công, trùng giờ (409),
  không tìm thấy (404).

## 6. Cách kiểm

Server chạy bằng Node thuần, không cần `npm install`.

1. Xem số dòng trước khi đổi giờ:
   ```
   node server/show-bookings.js
   ```
2. Chạy server ở cổng kiểm thử rồi đổi giờ lịch #1:
   ```
   PORT=5206 node server/index.js
   curl -s -X PATCH http://localhost:5206/api/bookings/1/reschedule \
     -H "content-type: application/json" \
     -d '{"startTime":"10:30","endTime":"11:30"}'
   ```
   → kỳ vọng HTTP 200, trả về `booking` mới.
3. Xem lại số dòng:
   ```
   node server/show-bookings.js
   ```
   → dòng cũ có `cancelled_at`, có thêm 1 dòng mới, **tổng số dòng tăng đúng 1**.
4. Trường hợp trùng giờ: tạo một lịch khác cùng phòng/ngày rồi đổi giờ đè lên nó
   → kỳ vọng HTTP **409**, dữ liệu giữ nguyên.
5. Dừng server, xóa `server/data.db` để trả về trạng thái sạch.
