# Quy ước dự án `device-api`

## Lệnh

- `npm start`: khởi động API tại cổng 3000 (`GET /devices` xem trạng thái thiết bị).
- `npm test`: chạy bộ kiểm thử tự động trong thư mục `test/`.
- `npm run check`: lệnh kiểm đầy đủ (chạy test và kiểm tên), phải qua hoàn toàn trước khi báo xong.
- `node scripts/check_names.js`: kiểm riêng tên tệp, đường dẫn route và tên hàm xử lý route.

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server và khai báo bảng `routes`.
- `src/routes/devices.js`: chứa các hàm xử lý route cho thiết bị (`onListDevices`, `onGetDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi danh sách thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js`: hàm trả JSON dùng chung `reply`, `replyError`, `readBody`.
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên tệp, route và hàm xử lý.

## Quy ước code

- Tên tệp mã nguồn và tệp test viết chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang `-` (không viết hoa giữa chừng), ví dụ `/devices/:code/borrow`.
- Hàm xử lý route của thiết bị đặt tên bắt đầu bằng `on` (như `onListDevices`), viết trong `src/routes/devices.js` và khai báo vào `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp thứ tự mã và so khớp tên người phải gọi `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm mới.
- Trả kết quả thành công bằng `reply` dạng `{ "ok": true, "data": ... }` và trả lỗi bằng `replyError` dạng `{ "ok": false, "code", "message" }` (từ `src/lib/reply.js`).

## Không được làm

- Không sửa tay `data/devices.json` và không để test ghi vào tệp này vì đây là sổ mượn thật của nhóm (test phải sao chép dữ liệu ra thư mục tạm).
- Không sửa `scripts/check_names.js` để cho qua lỗi vì đây là luật kiểm tên chung của nhóm; sai tên phải sửa đúng tên.
- Không cài thêm gói npm vì dự án dùng thuần Node 22 có sẵn để tránh phụ thuộc ngoài.
- Không tự `git commit` thay Nam vì Nam phải trực tiếp đọc diff và kiểm chứng thay đổi trước khi commit.
