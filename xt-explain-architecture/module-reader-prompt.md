# Mẫu lời dặn cho subagent đọc module

Điền các chỗ `<...>` rồi gửi cho subagent `code-explorer`, mỗi module một agent.

---

Bạn đọc code của **một module** trong dự án `<đường dẫn dự án>` để giúp viết tài liệu kiến trúc. Chỉ đọc, không sửa file nào. Không đọc `.env` hay file chứa khóa/token.

**Module của bạn:** `<tên module>` — `<1 câu: module lo việc gì>`
**Các file:** 
<danh sách file hoặc thư mục>

**Các module khác (để biết ranh giới, không cần đọc sâu):**
<mỗi module 1 dòng: tên — lo việc gì — thư mục>

**Các luồng nghiệp vụ cần lưu ý:** <danh sách tình huống người dùng đã biết, vd "gửi câu hỏi", "tải file lên">

Đọc hết các file của module. Đọc thêm code module khác chỉ ở chỗ nối với module của bạn.

**Trả về đúng các phần sau, mọi ý đều kèm `file:line`.** Ý nào không chỉ ra được `file:line` thì bỏ. Số dòng tính **riêng trong từng file** (dòng 1 là dòng đầu file đó), lấy từ công cụ đọc file, không ước lượng.

1. **Trách nhiệm** — 2–4 câu: module lo việc gì.
2. **Điểm vào** — các hàm/route/lớp mà bên ngoài gọi vào: tên, `file:line`, ai gọi.
3. **Phụ thuộc** — module này gọi module nào, gọi dịch vụ ngoài nào (DB, API, hàng đợi).
4. **Phần của module trong các luồng nghiệp vụ** — với mỗi luồng module tham gia: các bước module làm theo thứ tự, mỗi bước một dòng `việc xảy ra — hàm (file:line)`; các nhánh lỗi/đặc biệt với điều kiện và kết quả.
5. **Logic và quy tắc** — mỗi quy tắc: tình huống, cách xử lý với con số cụ thể (giới hạn, timeout, số lần thử lại, thứ tự ưu tiên), lý do nếu có comment hoặc thấy rõ, `file:line`. Ưu tiên: xung đột/đồng thời, lỗi/thử lại, kiểm tra đầu vào, bảo mật, cache/trạng thái, dọn dẹp.
6. **Từng file** — mỗi file: 1–2 câu làm gì; 1–5 hàm/lớp quan trọng, mỗi cái `tên (file:line) — việc nó làm`. Test/config: gom thành một dòng kèm số lượng.
7. **Điểm bất thường** — code không dùng, comment lệch code, giá trị viết cứng, chỗ có vẻ bug, dữ liệu nhạy cảm. Ghi là quan sát, chưa chạy thử.

Viết tiếng Việt, gạch đầu dòng, không mở bài kết bài.
