---
name: thuan-standard-note
description: 'Chuẩn hóa và nâng cấp file ghi chú (NOTE.md hoặc file note người dùng cung cấp) theo cấu trúc 2 phần tách biệt tùy loại note: với note học tập gồm (1) Làm rõ, sửa lỗi sai kèm giải thích ngắn và (2) Bổ sung kiến thức cần thiết; với note nhiệm vụ gồm (1) Làm rõ nhiệm vụ và (2) Đề xuất hướng thực hiện. Dùng khi người dùng gọi "thuan-standard-note", hỏi "note của tôi ổn không", hoặc yêu cầu chuẩn hóa note học tập / note nhiệm vụ.'
---

# Thuan Standard Note — Chuẩn hóa Ghi chú Học tập & Nhiệm vụ (`NOTE.md`)

Đọc file ghi chú hiện có của người dùng, nhận diện loại ghi chú (**Note học tập** hoặc **Note nhiệm vụ**), đánh giá độ rõ ràng/chính xác, sau đó biên tập lại thành bản ghi chú chuẩn với **2 phần tách bạch hoàn toàn**.

## Phân loại Note (Tự nhận diện ở Bước 1)

- **Loại A — Note học tập** *(ghi chép kiến thức, công nghệ, khái niệm, lệnh, quy trình...)*:
  - **Phần 1: Làm rõ các ý chính của bạn**
  - **Phần 2: Các ý bổ sung cần thiết**
- **Loại B — Note nhiệm vụ** *(ghi chú công việc cần làm, ý tưởng tính năng, kế hoạch, checklist, đề bài...)*:
  - **Phần 1: Làm rõ nhiệm vụ**
  - **Phần 2: Đề xuất**

*(Nếu một file có cả 2 tính chất, ưu tiên loại chiếm phần lớn nội dung hoặc hỏi nhanh người dùng nếu thực sự mơ hồ).*

## Nguyên tắc cốt lõi (Core Rules)

1. **Tách bạch 2 phần (Bắt buộc)**:
   - **Phần 1** chỉ làm rõ, hệ thống hóa và sửa lại đúng những gì người dùng đã ghi; tuyệt đối không trộn nội dung đề xuất hay kiến thức mới vào Phần 1.
   - **Phần 2** chứa toàn bộ phần bổ sung hoặc đề xuất mới của agent.
2. **Sửa lỗi sai / điểm mơ hồ và giải thích ngắn gọn lý do**:
   - **Với Note học tập**: Khi phát hiện thông tin sai lệch về mặt kỹ thuật/lịch sử trong Phần 1, **phải sửa lại cho đúng VÀ kèm giải thích ngắn gọn (1 câu)** để người dùng hiểu mình sai ở đâu (ví dụ: `*(Lưu ý sửa: Git do Linus Torvalds phát triển năm 2005; Microsoft chỉ mua lại GitHub năm 2018 chứ không tạo ra Git)*`). Nếu thiếu bước trung gian gây lỗi khi thực hành, bổ sung bước đó kèm ghi chú ngắn lý do.
   - **Với Note nhiệm vụ**: Khi phát hiện yêu cầu bị mâu thuẫn, thiếu đầu ra (output), hoặc dễ hiểu nhầm phạm vi, viết lại cho rành mạch (Mục tiêu / Phạm vi / Đầu ra / Ràng buộc) và **kèm giải thích ngắn gọn** vì sao cần làm rõ chỗ đó.
   - Gắn thêm **thuật ngữ chuẩn tiếng Anh** trong ngoặc bên cạnh cách diễn đạt bình dân khi cần, và gộp các ý lặp cho gọn.
3. **Ngắn gọn, đúng trọng tâm, không lan man**:
   - **Với Note học tập (Phần 2)**: Chỉ thêm **3–6 mục** thực sự thiết yếu cho việc thực hành hằng ngày (lệnh kiểm tra trạng thái, file cấu hình hay dùng, xử lý lỗi/xung đột, hoàn tác an toàn...). Không viết dài như sách giáo khoa.
   - **Với Note nhiệm vụ (Cả Phần 1 & Phần 2)**: Phải thật ngắn gọn, súc tích, ưu tiên bullet 1 dòng để đọc lướt nhanh; chỉ sửa lỗi/làm rõ điểm thực sự mơ hồ và nêu 2–4 đề xuất cốt lõi (thứ tự ưu tiên, rủi ro chính, điểm cần chốt), tuyệt đối không viết dài dòng hay mở rộng quá mức.
4. **Kiểm chứng trước khi sửa**:
   - Nếu có chi tiết kỹ thuật chưa chắc chắn (tên lệnh, cú pháp, hành vi mặc định, lịch sử công cụ), phải kiểm tra lại bằng tìm kiếm/tài liệu trước khi ghi vào note.

## Quy trình thực hiện (Steps)

### Bước 1: Đọc file note & Phân loại
- Đọc toàn bộ file note mục tiêu (mặc định là `NOTE.md` đang mở hoặc đường dẫn người dùng cung cấp).
- Xác định file thuộc **Loại A (Note học tập)** hay **Loại B (Note nhiệm vụ)**.
- Đánh dấu nội bộ: điểm đã tốt, chỗ sai/mơ hồ cần sửa + giải thích, chỗ lặp ý, và những điểm cần bổ sung/đề xuất ở Phần 2.

### Bước 2: Viết lại Phần 1
- **Nếu là Note học tập**: Đánh số mục theo mạch ý gốc của người dùng; sửa lỗi sai kèm giải thích 1 câu; đánh số `1 → 2 → 3` cho các quy trình nhiều bước.
- **Nếu là Note nhiệm vụ**: Viết ngắn gọn thành danh sách đầu việc rõ ràng (chia nhóm nếu có), chỉ kèm chú thích ngắn 1 câu ở chỗ thật sự mơ hồ/sai chính tả, và chốt ngắn gọn đầu ra mong đợi (1–2 dòng).

### Bước 3: Viết Phần 2
- **Nếu là Note học tập**: Chọn lọc 3–6 kiến thức/lệnh/lưu ý thực tế còn thiếu nhưng cần thiết nhất.
- **Nếu là Note nhiệm vụ**: Viết cô đọng theo 3 ý ngắn (mỗi ý 1–3 gạch đầu dòng gọn): thứ tự ưu tiên, lưu ý/rủi ro chính, và điểm cần chốt (nếu có).

### Bước 4: Lưu file & Phản hồi người dùng
- Cập nhật trực tiếp vào file note gốc (trừ khi người dùng yêu cầu lưu sang file mới).
- Trả lời người dùng ngắn gọn gồm 3 ý:
  1. **Nhận diện & Đánh giá ngắn**: File là note học tập hay note nhiệm vụ, đã ổn ở điểm nào.
  2. **Những gì đã làm rõ / sửa ở Phần 1** (nêu rõ lỗi sai hoặc điểm mơ hồ đã chỉnh).
  3. **Những gì đã bổ sung / đề xuất ở Phần 2**.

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

### Mẫu B — Note nhiệm vụ (giữ thật ngắn gọn, đọc lướt nhanh)
```markdown
# Nhiệm vụ: <Tên nhiệm vụ>

## Phần 1: Làm rõ nhiệm vụ

- **Mục tiêu**: <1 câu ngắn>
- **Các đầu việc chính**:
  1. <Đầu việc 1 — ngắn gọn, rõ ràng>
  2. <Đầu việc 2> *(Làm rõ: <1 câu ngắn nếu bản gốc mơ hồ/sai>)*
- **Đầu ra mong đợi**: <1–2 dòng ngắn>

---

## Phần 2: Đề xuất

1. **Ưu tiên thực hiện**: <Thứ tự làm gọn trong 1–3 ý>
2. **Lưu ý / Rủi ro**: <1–2 điểm dễ vướng nhất>
3. **Cần chốt thêm**: <1–2 câu hỏi mở nếu có>
```
