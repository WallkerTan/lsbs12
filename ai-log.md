# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Tại E:\Code\ai driven\ss13\resources\ex12\app, so sánh commit 3e0eeab với main, liệt kê mọi thay đổi hành vi API và cách tái hiện. Chỉ đọc, trả lời nhanh. | Phiên độc lập tìm sai khác về thứ tự, khoảng trắng, POST và trạng thái hủy | Dùng cùng tests/compat.test.js trên hai worktree |
| 2 | Giao agent làm lại bản refactor không đổi hành vi, thêm test cho những chỗ vừa tìm ra. | Tách handler cùng 7 test | npm test đạt 34/34 |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì — Báo cáo giữ nguyên hành vi dù POST hủy bị mất.
- Phát hiện bằng cách nào — Gửi POST /api/bookings/4/cancel trên cùng dữ liệu, 200 đổi thành 404.
- Đã xử lý và kiểm lại ra sao — Phục hồi cả POST và PATCH, kiểm phản hồi lẫn dữ liệu.

Codex thực hiện kiểm chứng tự động.
