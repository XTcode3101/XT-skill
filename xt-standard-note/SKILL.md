---
name: xt-standard-note
description: 'Chuẩn hóa file ghi chú (NOTE.md hoặc file note người dùng cung cấp): sửa thẳng vào note, làm rõ ý, hệ thống hóa mạch nội dung, sửa lỗi chính tả và lỗi kỹ thuật; không thêm đề xuất hay kiến thức mới ngoài ý gốc. Áp dụng cho note học tập, note nhiệm vụ và note họp. Dùng khi người dùng gọi "xt-standard-note", hỏi "note của tôi ổn không", hoặc yêu cầu chuẩn hóa note.'
---

# XT Standard Note — Chuẩn hóa Ghi chú (`NOTE.md`)

Đọc file ghi chú của người dùng, rồi **sửa thẳng vào note** thành bản rõ ràng, chính xác, mạch lạc. Bản sau khi sửa chỉ chứa đúng những ý người dùng đã ghi, không có phần đề xuất hay kiến thức mới của agent.

## Nguyên tắc cốt lõi

1. **Chỉ giữ ý gốc, không đề xuất:**
   - Làm rõ, hệ thống hóa, chuẩn hóa câu chữ và sửa lại đúng những gì người dùng đã ghi.
   - Không thêm phần "Đề xuất", "Bổ sung", ưu tiên, rủi ro, câu hỏi mở, hay kiến thức/lệnh mới ngoài ý gốc.
   - Người dùng có hỏi ý kiến hoặc nhờ brainstorm trong tin nhắn thì trả lời ở khung chat, không ghi vào note (trừ khi họ yêu cầu rõ).
2. **Sửa thẳng, giữ note sạch:**
   - Lỗi chính tả, câu lủng củng, thông tin kỹ thuật/lịch sử sai: sửa luôn cho đúng, viết tự nhiên. Không chèn ghi chú kiểu `*(Lưu ý sửa: ...)*` hay `*(Làm rõ: ...)*` vào note. Đã sửa gì thì nói trong tin nhắn trả lời.
   - Quy trình người dùng ghi bị thiếu bước trung gian khiến làm theo sẽ lỗi: thêm bước đó cho mạch lạc (đây là làm trọn ý gốc, không phải kiến thức mới).
   - Ý mâu thuẫn hoặc mơ hồ: viết lại cho rành mạch theo cách hiểu hợp lý nhất. Không chắc người dùng muốn nói gì thì giữ nguyên ý đó và hỏi trong tin nhắn.
   - Gắn **thuật ngữ chuẩn tiếng Anh** trong ngoặc cạnh cách nói bình dân khi cần; gộp ý lặp.
3. **Kiểm chứng trước khi sửa:** chi tiết kỹ thuật chưa chắc (tên lệnh, cú pháp, hành vi mặc định, lịch sử công cụ) thì kiểm tra bằng tìm kiếm/tài liệu trước khi sửa.
4. **Ngắn gọn:** ưu tiên gạch đầu dòng 1 dòng, đọc lướt được; giữ trọn các chi tiết thực tế (tên, số liệu, hạn chót, người phụ trách).

## Quy trình

### Bước 1: Đọc và nhận diện loại note
- Đọc toàn bộ file note (mặc định `NOTE.md` đang mở, hoặc đường dẫn người dùng đưa).
- Nhận diện loại để chọn bố cục: **note học tập** (kiến thức, khái niệm, lệnh, quy trình) hay **note nhiệm vụ / note họp** (công việc, kế hoạch, checklist, nội dung cuộc họp, đề bài). File có cả hai thì theo loại chiếm phần lớn.
- Đánh dấu nội bộ: chỗ sai, chỗ mơ hồ, chỗ lặp, thuật ngữ cần chuẩn hóa.

### Bước 2: Biên tập thẳng vào note
- **Note học tập:** sắp xếp, đánh số mục theo mạch ý gốc; quy trình nhiều bước đánh số `1 → 2 → 3`.
- **Note nhiệm vụ / note họp:** hệ thống hóa theo bố cục nội dung gốc, ví dụ `Bối cảnh / Ghi nhận từ buổi họp` → `Các đầu việc / Nhận định` → `Đầu ra mong đợi` (chỉ những phần người dùng có ghi).

### Bước 3: Lưu file và trả lời
- Cập nhật trực tiếp vào file note gốc (trừ khi người dùng yêu cầu lưu file mới).
- Trả lời ngắn gồm 2 ý:
  1. **Đánh giá ngắn:** loại note, điểm đã ổn.
  2. **Đã sửa gì:** liệt kê lỗi sai, điểm mơ hồ, chỗ đổi bố cục — mỗi điểm 1 dòng kèm lý do ngắn. Chỗ còn chưa rõ ý thì hỏi ở đây.

## Khung note sau khi sửa

### Note học tập
```markdown
# Ghi chú về <Tên chủ đề>

1. **<Ý gốc 1>**
   - <Diễn đạt rõ ràng, đã sửa lỗi, kèm thuật ngữ chuẩn nếu cần>

2. **<Ý gốc 2>**
   1. <Bước 1>
   2. <Bước 2>
```

### Note nhiệm vụ / note họp
```markdown
# <Note họp / Nhiệm vụ>: <Tên chủ đề>

## 1. <Bối cảnh / Ghi nhận từ buổi họp>
- <Ý ghi nhận 1>
- <Ý ghi nhận 2>

## 2. <Các đầu việc / Nhận định>
1. <Đầu việc 1 — người phụ trách, hạn chót nếu có>
2. <Đầu việc 2>

## 3. Đầu ra mong đợi *(nếu có trong note gốc)*
- <...>
```
