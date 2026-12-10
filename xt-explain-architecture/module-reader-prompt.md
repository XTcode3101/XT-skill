# Mẫu lời dặn cho subagent đọc code

Điền các chỗ `<...>` rồi gửi cho subagent `code-explorer`. Mặc định một subagent nhận toàn bộ code; khi SKILL.md quyết chia thì mỗi subagent nhận một phần. Đoạn đánh dấu "chỉ cho phần keo" giữ lại khi subagent nhận toàn bộ code hoặc nhận phần "keo"; bỏ đi với các phần khác.

---

Bạn đọc code trong dự án `<đường dẫn dự án>` để giúp viết tài liệu kiến trúc. Chỉ đọc, không sửa file nào. Không đọc `.env` hay file chứa khóa/token.

**Phần bạn phụ trách:**
- `<tên module 1>` — `<1 câu: lo việc gì>` — `<file/thư mục>`
- `<tên module 2>` — ...

**Các module khác** (agent khác phụ trách — chỉ cần biết ranh giới): <mỗi module 1 dòng: tên — lo việc gì — thư mục; không có thì ghi "không có">

**Các luồng nghiệp vụ cần lưu ý:** <danh sách tình huống người dùng, vd "gửi câu hỏi", "tải file lên">

Đọc hết các file trong phần của bạn. Code ngoài phần chỉ đọc ở chỗ nối trực tiếp.

**Trả về dữ kiện gọn, đúng các phần sau. Mọi ý kèm `file:line`;** ý nào không chỉ ra được `file:line` thì bỏ. Số dòng tính **riêng trong từng file** (dòng 1 là dòng đầu file đó), lấy từ công cụ đọc file, không ước lượng.

Với từng module:
1. **Trách nhiệm** — 2–4 câu: module lo việc gì.
2. **Điểm vào** — các hàm/route/lớp bên ngoài gọi vào: tên, `file:line`, ai gọi.
3. **Phụ thuộc** — module gọi module nào, dịch vụ ngoài nào (DB, API, hàng đợi).
4. **Phần của module trong các luồng nghiệp vụ** — với mỗi luồng module tham gia: các bước theo thứ tự, mỗi bước một dòng `việc xảy ra — hàm (file:line)`; các nhánh lỗi/đặc biệt với điều kiện và kết quả. Ghi rõ luồng vào từ đâu, ra đi đâu.
5. **Logic và quy tắc** — mỗi quy tắc: tình huống, cách xử lý với con số cụ thể (giới hạn, timeout, số lần thử lại, thứ tự ưu tiên), lý do nếu có comment hoặc thấy rõ, `file:line`. Ưu tiên: xung đột/đồng thời, lỗi/thử lại, kiểm tra đầu vào, bảo mật, cache/trạng thái, dọn dẹp.
6. **Từng file** — mỗi file: 1–2 câu làm gì; 1–5 hàm/lớp quan trọng, mỗi cái `tên (file:line) — việc nó làm`. Test/config: gom một dòng kèm số lượng.

Cho cả phần của bạn:
7. **Mẫu lặp lại** — những cách làm xuất hiện ở nhiều chỗ, cho thấy tư duy thiết kế: cách xử lý lỗi, chỗ đặt ranh giới tin cậy (dữ liệu nào bị nghi ngờ, kiểm ở đâu), cách giữ hoặc không giữ trạng thái, cách chia trách nhiệm. Mỗi mẫu: mô tả 1 câu, 2–4 chỗ xuất hiện (`file:line`), lý do nếu có comment.
8. **Điểm bất thường** — code không dùng, comment lệch code, giá trị viết cứng, chỗ có vẻ bug, dữ liệu nhạy cảm. Ghi là quan sát, chưa chạy thử.

*(Chỉ cho phần keo)* Bạn phụ trách cả phần "keo": điểm vào, router, cấu hình, khởi tạo và nối các module. Trả thêm:
9. **Khung luồng xuyên module** — với mỗi luồng nghiệp vụ: các module nó đi qua theo thứ tự, kèm hàm chuyển giao giữa hai module (`file:line`).

Viết tiếng Việt, gạch đầu dòng, không mở bài kết bài.
