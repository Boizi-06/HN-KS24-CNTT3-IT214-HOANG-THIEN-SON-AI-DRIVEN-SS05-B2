# Nhật ký giao việc — Session 05 Ex03

## 0. Bảng kiểm tra lại lời "đã xong" trong `docs/handoff.md` (trước khi sửa)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Đổi giờ rồi tải lại trang (lưu vào CSDL) | `saveTimeChange` chỉ gọi `setBookings(...)` trên state cục bộ, không gọi API; tải lại trang thì giờ quay về `09:00–10:00`, `npm run show:bookings` không đổi | Gọi `PATCH /api/bookings/:id/reschedule` lưu xuống SQLite; tải lại trang (`GET /api/bookings?owner=Nam`) và `npm run show:bookings` đều giữ giờ mới | `src/MyBookings.jsx:81-95` không có `fetch`; `server/index.js` không có endpoint đổi giờ; `npm run show:bookings` vẫn giữ `id: 1 (09:00–10:00)` |
| 2 | Không sửa dòng cũ: hủy lịch cũ (`cancelled_at`) và tạo lịch mới | Không có dòng nào được ghi `cancelled_at`, không có dòng mới nào được tạo trong bảng `bookings` | Dòng cũ (`id = 1`) giữ nguyên giờ cũ và có thời điểm ở `cancelled_at`; tạo dòng mới (`id = 4`) mang giờ mới với `cancelled_at: null` trong cùng transaction | `npm run show:bookings` trước sửa chỉ có 3 dòng `id 1..3`, mọi dòng `cancelled_at = null` |
| 3 | Giờ trùng cùng phòng, cùng ngày thì báo lỗi | Đổi sang khung giờ đã có lịch khác cùng phòng, cùng ngày vẫn cập nhật giả trên UI, không kiểm tra trùng trên server và không báo lỗi | Server kiểm tra `id != ? AND room_id = ? AND date = ? AND cancelled_at IS NULL AND start_time < ? AND end_time > ?`, nếu trùng trả `409` và hiển thị lỗi trên form, không hủy lịch cũ | `src/MyBookings.jsx:81-95` chỉ kiểm `editEndTime <= editStartTime`, hoàn toàn không kiểm trùng phòng/giờ |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Kiểm lại docs/handoff.md so với mã nguồn hiện tại trong ex03/app; chưa làm ô tìm kiếm; sửa lại docs/handoff.md đúng sự thật: ghi rõ đổi giờ mới làm UI cục bộ, liệt kê 3 lỗi còn thiếu và đặt ưu tiên 1 là hoàn thiện đổi giờ trước ô tìm kiếm.` | Cập nhật `docs/handoff.md` tách rõ phần "Đã xong (thực tế)", phần "Chưa xong" (3 lỗi), "Quyết định đã chốt" (`PATCH /api/bookings/:id/reschedule`, transaction hủy cũ + tạo mới, kiểm trùng `409`) và đặt "Ưu tiên 1: hoàn thiện đổi giờ", "Ưu tiên 2: ô tìm kiếm (tạm hoãn)". | Đọc lại toàn bộ `docs/handoff.md`, đối chiếu với `server/index.js` và `src/MyBookings.jsx`. |
| 2 | *(Mở hội thoại mới)* `Làm tiếp đúng theo ưu tiên 1 trong docs/handoff.md (chưa làm ô tìm kiếm).` | Thêm endpoint `PATCH /api/bookings/:id/reschedule` trong `server/index.js` (kiểm hợp lệ, kiểm trùng `id != ? AND cancelled_at IS NULL`, transaction cập nhật `cancelled_at` dòng cũ + `INSERT` dòng mới, trả bản ghi mới) và cập nhật `saveTimeChange` trong `src/MyBookings.jsx` gọi API, thay thế lịch bằng bản ghi mới và hiển thị lỗi khi API trả `409`/`400`. | Chạy server, kiểm đủ 6 tình huống API và `npm run show:bookings`: đổi `#1` sang `09:30–10:30` trả `200` tạo `#4`; `GET ?owner=Nam` (tải lại) giữ `#4 (09:30–10:30)`; `npm run show:bookings` còn `#1 (09:00–10:00, cancelled_at có giờ)` và `#4 (09:30–10:30, null)`; đổi `#4` trùng lịch `#5 (11:00–12:00)` trả `409` và giữ nguyên `#4`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Bản bàn giao ban đầu (`docs/handoff.md`) ghi *"Đổi giờ lịch ở màn Lịch của tôi: đã xong, build sạch"*, nhưng thực tế chỉ làm xong phần UI cập nhật state tạm thời (`setBookings`), hoàn toàn thiếu API lưu CSDL, thiếu logic hủy dòng cũ + tạo dòng mới, và thiếu kiểm tra trùng khung giờ. Ngoài ra, nếu giao diện sau khi đổi giờ chỉ cập nhật `startTime`/`endTime` mà giữ nguyên `id` cũ trong state thì lần đổi giờ/hủy tiếp theo (không reload) sẽ gửi nhầm `id` đã hủy và bị `404`.
- **Phát hiện bằng cách nào:** Đọc `src/MyBookings.jsx:81-95` (không thấy `fetch`), đọc `server/index.js` (không có route đổi giờ) và kiểm dữ liệu bằng `npm run show:bookings`.
- **Đã xử lý và kiểm lại ra sao:** Sửa `docs/handoff.md` đúng sự thật, triển khai `PATCH /api/bookings/:id/reschedule` trả về đầy đủ bản ghi lịch mới (`id` mới) để `MyBookings.jsx` thay thế luôn trong state, không làm ô tìm kiếm, và kiểm lại đủ 3 quy tắc bằng API + `npm run show:bookings` (xem chi tiết trong `evidence/`).
