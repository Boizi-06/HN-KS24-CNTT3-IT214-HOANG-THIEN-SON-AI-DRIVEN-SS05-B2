# Bàn giao: đổi giờ lịch đặt phòng

## Đã xong (thực tế đã kiểm chứng)
- Đã có bảng `bookings` kèm cột `cancelled_at` (`server/db.js`).
- Đã có các API nền: `GET /api/rooms`, `GET /api/bookings` (lọc `cancelled_at IS NULL`), `POST /api/bookings` (kiểm trùng lịch chưa hủy), `PATCH /api/bookings/:id/cancel` (hủy mềm ghi `cancelled_at`).
- Màn "Lịch của tôi" (`src/MyBookings.jsx`) mới dựng xong **giao diện form đổi giờ** (`Đổi giờ` → nhập `Từ`, `Đến` → `Lưu giờ`), nhưng hiện chỉ cập nhật state cục bộ (`setBookings`), **chưa lưu vào cơ sở dữ liệu**.

## Chưa xong (lỗi phát hiện khi kiểm lại bản bàn giao cũ)
1. **Chưa lưu đổi giờ vào CSDL:** `saveTimeChange` trong `src/MyBookings.jsx` không gọi API nào và `server/index.js` chưa có endpoint đổi giờ; tải lại trang hoặc xem bằng `npm run show:bookings` vẫn thấy giờ cũ.
2. **Chưa thực hiện quy tắc hủy cũ + tạo mới:** Chưa đánh dấu `cancelled_at` ở dòng lịch cũ và chưa tạo dòng lịch mới trong bảng `bookings`.
3. **Chưa kiểm tra trùng giờ khi đổi giờ:** Không chặn trường hợp đổi sang khung giờ trùng với lịch khác cùng phòng, cùng ngày.

## Quyết định đã chốt
- Đổi giờ phải lưu vào cơ sở dữ liệu (`server/data.db`).
- **Không sửa dòng cũ:** đánh dấu hủy lịch cũ (ghi thời điểm ISO-8601 vào `cancelled_at`) và tạo một dòng lịch mới với giờ mới trong cùng một giao dịch (transaction).
- **Kiểm tra trùng giờ:** trước khi hủy lịch cũ và tạo lịch mới, kiểm tra trùng cùng `room_id`, cùng `date`, chưa hủy (`cancelled_at IS NULL`) và khác chính lịch đang đổi (`id != ?`); nếu trùng thì trả `409` `{ "error": "Phòng đã có người đặt trong giờ này" }`, không hủy lịch cũ và hiển thị lỗi trên giao diện.
- **API đổi giờ:** `PATCH /api/bookings/:id/reschedule` với JSON body `{ startTime, endTime }`; trả `200` kèm bản ghi lịch mới (`id` mới) để giao diện cập nhật state chính xác (tải lại trang vẫn giữ giờ mới, sửa/hủy tiếp dùng đúng `id` mới).

## Việc tiếp theo (theo đúng thứ tự ưu tiên)
1. **Ưu tiên 1 (làm ngay):** Hoàn thiện chức năng đổi giờ theo đủ 3 quy tắc ở `server/index.js` và `src/MyBookings.jsx`; kiểm chứng bằng thao tác thực tế, gọi API và `npm run show:bookings`.
2. **Ưu tiên 2 (tạm hoãn — CHƯA làm ở bước này):** Chỉ sau khi đổi giờ đạt đủ 3 quy tắc mới thêm ô tìm kiếm cho danh sách ở màn "Lịch của tôi".
