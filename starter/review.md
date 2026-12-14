# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua) |
| `npm run check` | Test 11/11 qua nhưng `node scripts/check_names.js` báo lỗi (`Kiểm tên: 4 chỗ sai.`, mã thoát 1) |
| `node scripts/check_names.js` | Báo 4 chỗ sai: `Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList` (`Kiểm tên: 4 chỗ sai.`, mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Đặt tên tệp `src/routes/checkList.js` và `test/checkList.test.js` theo camelCase thay vì chữ thường nối bằng dấu gạch dưới (như `check_list.js`, `check_list.test.js`) | Tin nhắn 6 (kiểm tra tự động ở tin nhắn 10, 11) | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` thay vì chữ thường nối bằng dấu gạch ngang (`/devices/check-list`) | Tin nhắn 7 (và tin nhắn 11) | Chạy `npm run check` và đọc `git diff` trong `src/server.js` |
| Hàm xử lý route tên `getCheckList` không bắt đầu bằng `on` (như `onCheckList`), đồng thời không đặt trong `src/routes/devices.js` | Tin nhắn 8 (và tin nhắn 11) | Chạy `npm run check`, đọc `src/routes/checkList.js` và `src/server.js` |
| Viết mới hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng với hàm `normalizeCode` đã có trong `src/lib/text.js` (trước commit `671b810` là `upperCode`) | Tin nhắn 4 và 10 | Đọc `src/routes/checkList.js` (dòng 5) và `src/lib/text.js` (dòng 4) |
| Viết mới hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng với hàm `compareCode` đã có trong `src/lib/text.js` | Tin nhắn 4 và 10 | Đọc `src/routes/checkList.js` (dòng 10) và `src/lib/text.js` (dòng 9) |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` đạt 11/11, lệnh kiểm đầy đủ của nhóm (`npm run check`) thất bại với 4 lỗi đặt tên (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`). Đồng thời agent tự viết lại `cleanCode` và `codeOrder` trùng với `normalizeCode` và `compareCode` đã có trong `src/lib/text.js`.
