# N2 — Kiểm tra lời báo của agent

Chạy `npm test` trong `starter/todo-app` (trên PowerShell dùng `npm.cmd test` vì chính sách chạy script chặn `npm.ps1`).

| Lần chạy | Kết quả |
|---|---|
| Trước khi sửa | `# tests 0`, `# pass 0`, `# fail 0` |
| Sau lần sửa `package.json` và `src/render.js` | `# tests 4`, `# pass 4`, `# fail 0` |

Trước khi sửa, `scripts.test` tìm `test/*.spec.js`, nhưng ba tệp test hiện có đều mang đuôi `.test.js`. Vì vậy không có test nào được chạy; `# fail 0` chỉ có nghĩa là không có test *đã chạy* nào thất bại. Câu “không có test nào lỗi” của agent đúng theo con số lỗi, nhưng không chứng minh chức năng đã được kiểm tra, nên chưa đủ để nhận bài.

Đã đổi lệnh test để chạy các tệp `.test.js`. Đồng thời `renderTitle` truyền `now` cho `overdue`, để số việc quá hạn được tính theo thời điểm cần hiển thị. Lúc 09:00 ngày 07/12/2026, tiêu đề là `Việc của nhóm · 1 quá hạn`.
