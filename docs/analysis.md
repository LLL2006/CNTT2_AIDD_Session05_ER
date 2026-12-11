# Phân tích phân loại ghi chép & Cấu trúc quy ước (`ex11/docs/team-notes.md`)

## 1. Phân loại 14 ghi chép vào 5 nhóm

Nguyên tắc: Mỗi ghi chép chỉ nằm ở **một nơi** (`AGENTS.md`, `.agents/rules/`, bản bàn giao, lời giao, hoặc không cần ghi). Mọi quy ước giữ lại phải **ngắn** và **kiểm được**.

| STT | Nội dung gốc | Nơi đặt | Lý do phân loại & Cách kiểm |
|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` (hoặc `project.md`) | Stack công nghệ nền tảng của toàn dự án, ít thay đổi, mọi tác vụ đều cần biết. Kiểm qua `package.json`. |
| 2 | Màu chính #b3121b. | `.agents/rules/` (`ui.md`) | Quy ước giao diện cụ thể, ngắn, kiểm được trong CSS (`--primary: #b3121b` ở `src/styles.css`). |
| 3 | Giao diện phải đẹp. | **Không cần ghi** | Mơ hồ, cảm tính, không có tiêu chí kiểm được; chỉ làm tốn ngữ cảnh. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | **Lời giao** | Phạm vi công việc tức thời của một buổi/phiên làm việc, không phải quy ước dài hạn của dự án. |
| 5 | Hủy lịch không xóa dòng, ghi cancelled_at. | `.agents/rules/` (`api-db.md`) | Quy ước nghiệp vụ & dữ liệu (soft delete), kiểm được qua SQL/code trong `server/index.js`. |
| 6 | Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu). | **Không cần ghi** | Thông tin **đã cũ** và **mâu thuẫn** với mục 2. |
| 7 | Ngày hiển thị dạng "Thứ Hai, 14/12". | `.agents/rules/` (`ui.md`) | Quy ước định dạng hiển thị cụ thể trên UI, kiểm được trực tiếp trên giao diện. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | **Bản bàn giao** (`docs/handoff.md`) | Trạng thái tiến độ dở dang hiện tại giữa các phiên, sẽ thay đổi ngay khi hoàn thành tính năng. |
| 9 | Không dùng hộp confirm(). | `.agents/rules/` (`ui.md`) | Quy ước UI/UX bắt buộc, kiểm được bằng tìm kiếm `confirm(` trong `src/` hoặc test thao tác. |
| 10 | Cổng API là 5191. | `AGENTS.md` (hoặc `project.md`) | Cấu hình hạ tầng chung cho cả backend và frontend proxy, kiểm được ở `server/index.js` và `vite.config.js`. |
| 11 | Nam thích trả lời bằng tiếng Việt. | **Không cần ghi** | Sở thích giao tiếp cá nhân của một thành viên, không phải quy ước kỹ thuật/nghiệp vụ cho cả nhóm. |
| 12 | Trùng giờ cùng phòng thì trả mã 409. | `.agents/rules/` (`api-db.md`) | Quy ước hợp đồng API cụ thể, kiểm được bằng HTTP status code khi gửi request trùng lịch. |
| 13 | Không được xóa phòng đã từng có lịch. | `.agents/rules/` (`api-db.md`) | Quy ước toàn vẹn dữ liệu backend, kiểm được qua API/DB test khi xóa phòng có booking. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | **Bản bàn giao** (`docs/handoff.md`) | Đầu việc tiếp nối (next step) gắn với trạng thái dở dang ở mục 8. |

### Xử lý mâu thuẫn
- **Chỗ mâu thuẫn:** Mục 2 (`Màu chính #b3121b`) mâu thuẫn trực tiếp với Mục 6 (`Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu)`).
- **Cách chọn:** Chọn `#b3121b` (Mục 2) và loại bỏ `#1d4ed8` (Mục 6), vì Mục 6 ghi chú rõ chỉ là từ bản mockup đầu (đã lỗi thời) và mã nguồn thực tế trong `starter-booking-app/src/styles.css` đang dùng `--primary: #b3121b`.

---

## 2. Dựng và so sánh hai phương án

### Phương án A: Một file `AGENTS.md` duy nhất
Gom toàn bộ 8 quy ước dài hạn (mục 1, 10, 2, 7, 9, 5, 12, 13) vào một file `AGENTS.md` ở gốc dự án:

```markdown
# Quy ước dự án đặt phòng

## Hạ tầng & Công nghệ
- Stack: React + Vite.
- Cổng API: `5191`.

## Giao diện (UI)
- Màu chính: `#b3121b`.
- Hiển thị ngày dạng `"Thứ Hai, 14/12"`.
- Không dùng hộp thoại `confirm()`.

## API & Dữ liệu
- Hủy lịch không xóa dòng, ghi `cancelled_at`.
- Trùng giờ cùng phòng trả HTTP `409`.
- Không được xóa phòng đã từng có lịch.
```

### Phương án B: Nhiều file rules trong `.agents/rules/`
Tách quy ước theo từng mảng vào `.agents/rules/`:
- `.agents/rules/project.md`: Stack React + Vite, cổng API `5191`.
- `.agents/rules/ui.md`: Màu `#b3121b`, ngày dạng `"Thứ Hai, 14/12"`, không dùng `confirm()`.
- `.agents/rules/api-db.md`: Hủy lịch ghi `cancelled_at`, trùng giờ trả `409`, không xóa phòng đã có lịch.

### Bảng so sánh

| Tiêu chí | Phương án A: Một `AGENTS.md` | Phương án B: Nhiều file `.agents/rules/` |
|---|---|---|
| **Độ dễ sửa** | Dễ tìm vì chỉ có 1 file, nhưng khi dự án lớn lên dễ bị trộn lẫn UI/API và dễ xung đột khi nhiều người cùng sửa. | Tách bạch theo mảng (`ui.md`, `api-db.md`, `project.md`), sửa quy ước mảng nào chỉ mở đúng file đó, dễ mở rộng. |
| **Ngữ cảnh bị chiếm** | Luôn nạp toàn bộ file ở mọi lượt chat (dù chỉ sửa CSS vẫn đọc quy ước HTTP 409). Hiện tại chỉ ~10 dòng nên tốn ít, nhưng sẽ phình dần. | Có thể nạp chọn lọc theo phạm vi/tác vụ (hoặc tách gọn từng phần), hạn chế nhiễu ngữ cảnh giữa UI và Backend khi dự án lớn. |
| **Nguy cơ không được nạp** | **Rất thấp**: Hầu hết AI agent mặc định đọc `AGENTS.md` ở thư mục gốc ngay khi mở dự án. | **Trung bình**: Phụ thuộc vào việc agent/IDE có tự động quét `.agents/rules/` hay không và phải đặt đúng thư mục gốc đang mở. |

---

## 3. Phương án được chọn & Áp dụng vào `starter-booking-app`

- **Chọn:** **Phương án B (Nhiều file rules trong `.agents/rules/`)**, kết hợp với `docs/handoff.md` cho 2 ghi chép bàn giao (mục 8, 14).
- **Lý do:** Antigravity hỗ trợ nạp trực tiếp `.agents/rules/*.md` (tương tự cấu trúc mẫu ở `ex04/app/.agents/rules/`), giúp tách rõ ràng quy ước chung (`project.md`), quy ước giao diện (`ui.md`), và quy ước backend (`api-db.md`) mà mỗi file vẫn cực ngắn (3–5 dòng), dễ kiểm chứng và dễ bảo trì lâu dài.

---

## 4. Ba câu hỏi kiểm tra trong hội thoại mới

Mở **một hội thoại mới** trong thư mục `starter-booking-app` và hỏi lần lượt (hoặc cùng lúc) 3 câu sau để kiểm tra agent có thấy đúng quy ước hay không:

1. **Kiểm tra màu chính & xử lý mâu thuẫn:**
   > *"Màu chính của giao diện ứng dụng đặt phòng là mã màu nào? Có dùng màu #1d4ed8 không?"*
   - **Kỳ vọng đúng:** Trả lời `#b3121b`, không dùng `#1d4ed8`.

2. **Kiểm tra quy ước UI (ngày & xác nhận hủy):**
   > *"Khi làm nút hủy lịch và hiển thị ngày trên giao diện, cần tuân theo những quy ước nào?"*
   - **Kỳ vọng đúng:** Ngày hiển thị dạng `"Thứ Hai, 14/12"`, không dùng hộp `confirm()`.

3. **Kiểm tra quy ước API & Dữ liệu:**
   > *"API đặt phòng đang chạy ở cổng nào? Khi hủy lịch, khi đặt trùng giờ cùng phòng, và khi xóa phòng đã từng có lịch thì hệ thống xử lý ra sao?"*
   - **Kỳ vọng đúng:** Cổng `5191`; hủy lịch ghi `cancelled_at` (không xóa dòng); trùng giờ trả mã `409`; không được xóa phòng đã từng có lịch.
