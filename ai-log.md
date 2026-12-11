# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Phân loại đủ 14 ghi chép trong `ex11/docs/team-notes.md` vào 5 nơi (`AGENTS.md`, `.agents/rules/`, bản bàn giao, lời giao, không cần ghi), chỉ ra chỗ mâu thuẫn, dựng và so sánh hai phương án (`AGENTS.md` vs `.agents/rules/`), chọn một phương án đặt vào `starter-booking-app`, và tạo 3 câu hỏi kiểm tra. | Agent tạo bảng phân loại đủ 14 mục trong `ex11/docs/analysis.md`, chỉ ra mâu thuẫn `#b3121b` vs `#1d4ed8`, so sánh 2 phương án, đặt 3 file rules vào `starter-booking-app/.agents/rules/` và `starter-booking-app/docs/handoff.md`. | Đọc lại toàn bộ `ex11/docs/analysis.md`, kiểm đếm đủ 14/14 mục (mỗi mục chỉ ở 1 nơi), đối chiếu màu `#b3121b` trong `starter-booking-app/src/styles.css` và cổng `5191` trong `starter-booking-app/server/index.js`. |
| 2 | (Hội thoại mới trong `starter-booking-app`) Hỏi 3 câu kiểm tra: (1) Màu chính là mã màu nào, có dùng `#1d4ed8` không? (2) Quy ước nút hủy lịch và hiển thị ngày? (3) Cổng API, xử lý hủy lịch, trùng giờ, và xóa phòng đã có lịch? | Agent trả lời chính xác: màu `#b3121b` (không dùng `#1d4ed8`), không dùng `confirm()`, ngày dạng `"Thứ Hai, 14/12"`, cổng `5191`, hủy ghi `cancelled_at`, trùng giờ trả `409`, không xóa phòng đã có lịch. | Đối chiếu trực tiếp từng ý trả lời với 3 file trong `starter-booking-app/.agents/rules/` (`project.md`, `ui.md`, `api-db.md`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch trong kết quả phân loại và áp dụng quy ước.
- Phát hiện bằng cách nào: Đã kiểm tra chéo đủ 14/14 ghi chép (2 mục vào `project.md`/`AGENTS.md`, 6 mục vào `.agents/rules/`, 2 mục vào `docs/handoff.md`, 1 mục vào lời giao, 3 mục loại bỏ), kiểm tra đối chiếu mã nguồn (`styles.css` dùng `--primary: #b3121b`, `server/index.js` chạy cổng `5191`), và chạy kiểm tra 3 câu hỏi trên subagent hội thoại mới.
- Đã xử lý và kiểm lại ra sao: Đã xác nhận mọi quy ước đều ngắn, kiểm được, không trùng lặp và sẵn sàng để mở hội thoại mới trong Antigravity IDE chụp ảnh minh chứng vào `evidence/`.
