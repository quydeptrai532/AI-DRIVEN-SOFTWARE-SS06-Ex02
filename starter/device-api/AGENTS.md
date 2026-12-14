# Quy ước dự án `device-api`

## Lệnh
- Chạy kiểm tra đầy đủ (test và kiểm tên): `npm run check`
- Chạy kiểm thử đơn vị: `npm test`
- Kiểm tra quy ước tên: `node scripts/check_names.js`
- Khởi chạy API: `npm start`
- Xem trạng thái thay đổi git: `git status`

## Cấu trúc thư mục
- `src/server.js`: khai báo bảng `routes`, `matchRoute` và `createServer` chạy ở cổng `3000`.
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc ghi dữ liệu qua `readDevices` và `writeDevices`.
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js`: hàm phản hồi HTTP `reply`, `replyError` và `readBody`.
- `data/devices.json`: dữ liệu thiết bị gốc của nhóm.
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên của nhóm.
- `test/start_server.js`: `startServer` tạo bản sao dữ liệu tạm cho các tệp test như `test/devices.test.js`.

## Quy ước code
- Tên tệp mã nguồn và tệp test dùng chữ thường nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `check_list.test.js`.
- Đường dẫn route API dùng chữ thường nối bằng dấu gạch ngang `-` (không viết hoa), ví dụ `/devices/:code/borrow`, `/devices/check-list`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` (ví dụ `onListDevices`, `onCheckList`), đặt trong `src/routes/devices.js` (hoặc tệp route tương ứng) và đăng ký vào `routes` trong `src/server.js`.
- Chuẩn hóa mã, xếp thứ tự mã và so tên người phải gọi lại `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm mới trùng chức năng.
- Trả phản hồi thành công dùng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi dùng `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.

## Không được làm
- Không sửa tay và không để test hay code thử ghi vào `data/devices.json` (đây là sổ mượn thật của nhóm; test phải dùng `startServer` để chép dữ liệu ra thư mục tạm).
- Không sửa hay xóa `scripts/check_names.js` để cho qua lỗi (đây là luật đặt tên chung của nhóm; sai tên thì sửa lại tên cho đúng).
- Không cài thêm gói npm ngoài (dự án dùng Node thuần `node:http` và không dùng thư viện ngoài).
- Không tự chạy `git add` hay `git commit` thay Nam (để Nam đọc diff kiểm tra trước rồi mới commit).
