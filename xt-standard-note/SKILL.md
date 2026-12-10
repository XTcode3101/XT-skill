---
name: xt-standard-note
description: 'Chuẩn hóa file ghi chú (NOTE.md hoặc file note người dùng cung cấp) tùy loại note: với note học tập gồm 2 phần tách biệt là (1) Làm rõ, sửa lỗi sai kèm giải thích ngắn và (2) Bổ sung kiến thức cần thiết; với note nhiệm vụ / note họp chỉ làm rõ, hệ thống hóa gọn gàng nội dung gốc và các đầu việc, không thêm phần đề xuất của AI. Dùng khi người dùng gọi "xt-standard-note", hỏi "note của tôi ổn không", hoặc yêu cầu chuẩn hóa note học tập / note nhiệm vụ / note họp.'
---

# XT Standard Note — Chuẩn hóa Ghi chú Học tập & Nhiệm vụ (`NOTE.md`)

Đọc file ghi chú hiện có của người dùng, nhận diện loại ghi chú (**Note học tập** hoặc **Note nhiệm vụ / Note họp**), đánh giá độ rõ ràng/chính xác, sau đó biên tập lại thành bản ghi chú chuẩn theo đúng cấu trúc từng loại.

## Phân loại Note (Tự nhận diện ở Bước 1)

- **Loại A — Note học tập** *(ghi chép kiến thức, công nghệ, khái niệm, lệnh, quy trình...)* — **gồm 2 phần tách biệt**:
  - **Phần 1: Làm rõ các ý chính của bạn**
  - **Phần 2: Các ý bổ sung cần thiết**
- **Loại B — Note nhiệm vụ / Note họp** *(ghi chú cuộc họp, công việc cần làm, nhận định/ý tưởng tính năng, kế hoạch, checklist, đề bài...)* — **chỉ chuẩn hóa nội dung gốc (không có phần Đề xuất)**:
  - Chỉ làm rõ, hệ thống hóa gọn gàng nội dung cuộc họp / bối cảnh và các nhận định / đầu việc người dùng đã ghi; **tuyệt đối không thêm phần Đề xuất của agent vào file note**.

*(Nếu một file có cả 2 tính chất, ưu tiên loại chiếm phần lớn nội dung hoặc hỏi nhanh người dùng nếu thực sự mơ hồ).*

## Nguyên tắc cốt lõi (Core Rules)

1. **Bảo toàn ý gốc & Không tự ý trộn đề xuất của AI**:
   - **Với Note học tập**: Bắt buộc tách bạch 2 phần — **Phần 1** chỉ làm rõ, hệ thống hóa và sửa lại đúng những gì người dùng đã ghi (không trộn kiến thức mới vào Phần 1); **Phần 2** chứa phần kiến thức thực hành bổ sung của agent.
   - **Với Note nhiệm vụ / Note họp**: Chỉ làm rõ, sửa lỗi diễn đạt/chính tả và sắp xếp lại đúng những gì người dùng đã ghi; **không sinh thêm mục Đề xuất** (không tự thêm ưu tiên, rủi ro, câu hỏi hay tính năng mới của AI vào file note). Nếu người dùng có hỏi thêm ý kiến/brainstorm trong tin nhắn, chỉ trả lời ở khung chat chứ không ghi vào file note (trừ khi người dùng yêu cầu rõ).
2. **Sửa lỗi sai / điểm mơ hồ và giải thích ngắn gọn lý do**:
   - **Với Note học tập**: Khi phát hiện thông tin sai lệch về mặt kỹ thuật/lịch sử trong Phần 1, **phải sửa lại cho đúng VÀ kèm giải thích ngắn gọn (1 câu)** để người dùng hiểu mình sai ở đâu (ví dụ: `*(Lưu ý sửa: Git do Linus Torvalds phát triển năm 2005; Microsoft chỉ mua lại GitHub năm 2018 chứ không tạo ra Git)*`). Nếu thiếu bước trung gian gây lỗi khi thực hành, bổ sung bước đó kèm ghi chú ngắn lý do.
   - **Với Note nhiệm vụ / Note họp**: Sửa lỗi chính tả và câu chữ lủng củng; khi gặp điểm mâu thuẫn, dễ hiểu nhầm nguyên nhân hoặc mơ hồ phạm vi, viết lại cho rành mạch và **kèm chú thích ngắn (1 câu)** `*(Làm rõ: ...)*` ở chỗ cần thiết.
   - Gắn thêm **thuật ngữ chuẩn tiếng Anh** trong ngoặc bên cạnh cách diễn đạt bình dân khi cần, và gộp các ý lặp cho gọn.
3. **Ngắn gọn, đúng trọng tâm, không lan man**:
   - **Với Note học tập (Phần 2)**: Chỉ thêm **3–6 mục** thực sự thiết yếu cho việc thực hành hằng ngày (lệnh kiểm tra trạng thái, file cấu hình hay dùng, xử lý lỗi/xung đột, hoàn tác an toàn...). Không viết dài như sách giáo khoa.
   - **Với Note nhiệm vụ / Note họp**: Phải thật ngắn gọn, súc tích, ưu tiên bullet 1 dòng để đọc lướt nhanh, giữ trọn vẹn các chi tiết thực tế từ cuộc họp hoặc đề bài.
4. **Kiểm chứng trước khi sửa**:
   - Nếu có chi tiết kỹ thuật chưa chắc chắn (tên lệnh, cú pháp, hành vi mặc định, lịch sử công cụ), phải kiểm tra lại bằng tìm kiếm/tài liệu trước khi ghi vào note.

## Quy trình thực hiện (Steps)

### Bước 1: Đọc file note & Phân loại
- Đọc toàn bộ file note mục tiêu (mặc định là `NOTE.md` đang mở hoặc đường dẫn người dùng cung cấp).
- Xác định file thuộc **Loại A (Note học tập)** hay **Loại B (Note nhiệm vụ / Note họp)**.
- Đánh dấu nội bộ: điểm đã tốt, chỗ sai/mơ hồ cần sửa + giải thích, chỗ lặp ý (và những điểm cần bổ sung ở Phần 2 nếu là Note học tập).

### Bước 2: Biên tập nội dung gốc
- **Nếu là Note học tập (Phần 1)**: Đánh số mục theo mạch ý gốc của người dùng; sửa lỗi sai kèm giải thích 1 câu; đánh số `1 → 2 → 3` cho các quy trình nhiều bước.
- **Nếu là Note nhiệm vụ / Note họp (Toàn bộ file)**: Hệ thống hóa ngắn gọn theo đúng bố cục nội dung gốc (ví dụ: Ghi nhận từ buổi họp / Bối cảnh → Nhận định / Các đầu việc chính → Đầu ra mong đợi nếu có), chỉ kèm chú thích ngắn 1 câu ở chỗ thật sự mơ hồ hoặc sai chính tả.

### Bước 3: Viết Phần 2 *(Chỉ áp dụng cho Loại A — Note học tập)*
- **Nếu là Note học tập**: Chọn lọc 3–6 kiến thức/lệnh/lưu ý thực tế còn thiếu nhưng cần thiết nhất.
- **Nếu là Note nhiệm vụ / Note họp**: Bỏ qua bước này (không tạo Phần 2).

### Bước 4: Lưu file & Phản hồi người dùng
- Cập nhật trực tiếp vào file note gốc (trừ khi người dùng yêu cầu lưu sang file mới).
- Trả lời người dùng ngắn gọn:
  1. **Nhận diện & Đánh giá ngắn**: File là note học tập hay note nhiệm vụ / note họp, đã ổn ở điểm nào.
  2. **Những gì đã làm rõ / sửa trong note** (nêu rõ lỗi sai hoặc điểm mơ hồ đã chỉnh).
  3. *(Chỉ với Note học tập)* **Những gì đã bổ sung ở Phần 2** *(nếu người dùng có đặt câu hỏi / nhờ brainstorm thêm ngoài lề thì trả lời riêng trong khung chat)*.

## Khung chuẩn của file Note sau khi sửa

### Mẫu A — Note học tập
```markdown
# Ghi chú về <Tên chủ đề>

## Phần 1: Làm rõ các ý chính của bạn

1. **<Ý gốc 1>**
   - <Diễn đạt rõ ràng, kèm thuật ngữ chuẩn>
   - *(Lưu ý sửa: <Giải thích ngắn 1 câu nếu ý gốc có chỗ sai/thiếu bước>)*

2. **<Ý gốc 2>**
   - <Quy trình hoặc khái niệm đã được làm mượt>

---

## Phần 2: Các ý bổ sung cần thiết

1. **<Kiến thức / Lệnh bổ sung 1>**
   - `lệnh` / `file`: <Công dụng ngắn gọn + lưu ý thực tế>
```

### Mẫu B — Note nhiệm vụ / Note họp (ngắn gọn, chỉ làm rõ ý gốc, không có phần Đề xuất)
```markdown
# <Note họp / Nhiệm vụ>: <Tên chủ đề / nhiệm vụ>

## 1. <Nội dung ghi nhận / Bối cảnh> *(nếu có)*

- <Ý ghi nhận 1 — ngắn gọn, rõ ràng>
- <Ý ghi nhận 2> *(Làm rõ: <1 câu ngắn nếu bản gốc mơ hồ/sai>)*

## 2. <Các đầu việc / Nhận định chính>

1. <Đầu việc / Nhận định 1 — ngắn gọn, bám sát ý gốc>
2. <Đầu việc / Nhận định 2>
```
*(Nếu note nhiệm vụ không có phần ghi nhận họp riêng, có thể gom gọn thành `Mục tiêu` → `Các đầu việc chính` → `Đầu ra mong đợi` dựa trên đúng thông tin người dùng đã ghi).*
