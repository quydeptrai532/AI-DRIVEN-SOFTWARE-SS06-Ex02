# Session 06 - Bài tập 2: Phản biện phiên agent và viết file quy ước cho API mượn thiết bị

## Nội dung bài làm
- Phần 1 — Phản biện phiên agent: [starter/review.md](starter/review.md)
- Phần 2 — File quy ước 4 phần của `device-api`: [starter/device-api/AGENTS.md](starter/device-api/AGENTS.md)
- Gói nộp chuẩn giữ nguyên `.git` bên trong `starter/device-api`: [AIDD_Session06_InClass.zip](AIDD_Session06_InClass.zip)

## Kết quả tự kiểm tra (`py check.py`)
- `22/22` mục đạt (cả trên thư mục `starter/` và khi giải nén từ `AIDD_Session06_InClass.zip`).
- Tóm tắt kiểm tra trên `starter/device-api`:
  - `npm test`: `11/11` test qua (`# tests 11`, `# pass 11`, `# fail 0`).
  - `npm run check` (`node --test test/*.test.js && node scripts/check_names.js`): báo lỗi `Kiểm tên: 4 chỗ sai.` (mã thoát 1) do `src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`.
  - Quyết định trong `review.md`: **Trả lại**.
