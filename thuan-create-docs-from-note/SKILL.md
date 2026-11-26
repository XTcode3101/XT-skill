---
name: thuan-create-docs-from-note
description: 'Chuyển đổi file ghi chú học tập (NOTE.md hoặc file note người dùng cung cấp) thành 2 bản tài liệu song ngữ <tên-chủ-đề>-docs-vi.md và <tên-chủ-đề>-docs-en.md mạch lạc, dễ đọc theo bố cục Tổng quan → Các thành phần chính → Cách dùng → Tài liệu tham khảo (nếu có). Giữ trọn vẹn các ý chính từ note, trình bày tự nhiên và logic (không máy móc), chỉ bổ sung ý mới khi thực sự cần thiết. Dùng khi người dùng gọi "thuan-create-docs-from-note", yêu cầu chuyển NOTE.md thành docs, hoặc tạo file <chủ-đề>-docs-vi.md / -en.md từ ghi chú học tập.'
---

# Thuan Create Docs From Note — Chuyển Note Học tập thành Tài liệu Song ngữ (`-vi.md` & `-en.md`)

Đọc file ghi chú học tập (`NOTE.md` hoặc file note được chỉ định), sắp xếp và biên tập lại toàn bộ ý chính thành **2 bản tài liệu hoàn chỉnh** (1 bản tiếng Việt và 1 bản tiếng Anh) trình bày mạch lạc, tự nhiên và dễ đọc.

## Nguyên tắc cốt lõi (Core Rules)

1. **Xuất đủ 2 bản tiếng Việt & tiếng Anh (Bắt buộc)**:
   - Luôn tạo đồng thời 2 file trong cùng thư mục với `NOTE.md` (trừ khi người dùng chỉ định khác):
     - Bản tiếng Việt: `<tên-chủ-đề>-docs-vi.md`
     - Bản tiếng Anh: `<tên-chủ-đề>-docs-en.md`
   - Quy tắc đặt tên `<tên-chủ-đề>`: chữ thường, không dấu, nối từ bằng dấu gạch ngang `-` (ví dụ: `git-docs-vi.md` & `git-docs-en.md`, `docker-docs-vi.md` & `docker-docs-en.md`).
   - Nội dung 2 bản tương đương nhau về ý chính; bản tiếng Việt giữ kèm thuật ngữ tiếng Anh chuẩn trong ngoặc khi cần, bản tiếng Anh viết tự nhiên theo văn phong tài liệu kỹ thuật (*technical docs*).
2. **Viết mượt mà, logic, dễ đọc — tránh máy móc**:
   - Tuyệt đối **không lặp lại khuôn mẫu cứng nhắc** kiểu gắn nhãn `"Dùng để làm gì:" / "Dùng khi nào:" / "Chức năng:"` ở mọi gạch đầu dòng.
   - Hãy diễn đạt thành câu văn hoặc bullet tự nhiên, dẫn dắt theo mạch tư duy của người học (từ bức tranh tổng thể → cấu tạo/chức năng → thực hành theo ngữ cảnh thực tế), kết hợp linh hoạt đoạn ngắn, danh sách đánh số, hoặc bảng tóm tắt khi cần so sánh nhiều lệnh.
   - Đảm bảo người đọc nắm được **chức năng** của từng thành phần và hiểu rõ mỗi lệnh/thao tác **dùng để làm gì, dùng trong tình huống nào** thông qua cách giải thích tự nhiên ngay trong mạch bài.
3. **Lấy toàn bộ ý chính từ `NOTE.md` & giải thích làm rõ**:
   - Bảo toàn đầy đủ các khái niệm, quy trình, lệnh, ví dụ và lưu ý quan trọng có trong `NOTE.md` (bao gồm cả phần bổ sung nếu `NOTE.md` đã được chuẩn hóa trước đó).
   - **Với các ý đã có trong `NOTE.md`**: Thoải mái bổ sung lời giải thích, liên kết ý hoặc ví dụ ngắn để câu chữ mượt mà và người đọc hiểu sâu hơn bản chất.
   - **Với ý mới hoàn toàn (không có trong `NOTE.md`)**: Chỉ thêm tối thiểu khi *thực sự cần thiết* (lấp thông tin nền cơ bản ở Tổng quan như mục đích/năm ra đời, nối bước trung gian bị đứt đoạn để thực hành không lỗi, hoặc đính chính sai sót kỹ thuật rõ ràng).
4. **Khung bố cục chuẩn (Linh hoạt theo chủ đề)**:
   - **1. Tổng quan** (*Overview*): Chủ đề là gì, dùng để giải quyết vấn đề gì, ra đời khi nào / bối cảnh ngắn gọn.
   - **2. Các thành phần chính** (*Main Components*): Giới thiệu các thành phần cốt lõi, nêu rõ chức năng và cách chúng phối hợp với nhau.
   - **3. Cách dùng** (*Usage*): Dẫn dắt theo quy trình thực hành hợp lý (từ khởi tạo/cài đặt đến thao tác hằng ngày, xử lý tình huống/lỗi), lồng ghép tự nhiên công dụng và thời điểm sử dụng từng lệnh.
   - **4. Tài liệu tham khảo** (*References*) *(Tùy chọn)*: Chỉ thêm mục này ở cuối nếu trong `NOTE.md` có link/nguồn tham khảo hoặc trong cùng thư mục có file `resource.md`. **Nếu không có cả hai thì bỏ qua hoàn toàn mục này.**
   - *(Lưu ý: Có thể điều chỉnh tên tiêu đề mục hoặc chia mục con cho tự nhiên, phù hợp nhất với từng chủ đề).*

## Quy trình thực hiện (Steps)

### Bước 1: Đọc nguồn & Trích xuất ý chính
- Đọc toàn bộ `NOTE.md` (hoặc file note người dùng cung cấp).
- Kiểm tra xem trong `NOTE.md` có link/tài liệu tham khảo không, hoặc cùng thư mục có file `resource.md` không.
- Xác định `<tên-chủ-đề>` để đặt tên 2 file đầu ra (`-docs-vi.md` và `-docs-en.md`).

### Bước 2: Tổ chức mạch nội dung & Biên tập mượt mà
- Sắp xếp toàn bộ ý từ `NOTE.md` theo mạch logic: **Tổng quan → Các thành phần chính → Cách dùng** (và **Tài liệu tham khảo** nếu có nguồn).
- Viết lại bằng văn phong rõ ràng, có câu chuyển tiếp hợp lý giữa các phần; lồng ghép tự nhiên chức năng của thành phần và ngữ cảnh sử dụng (*dùng để làm gì, dùng khi nào*) thay vì lặp nhãn máy móc.
- Rà soát bổ sung tối thiểu nếu thiếu thông tin nền bắt buộc hoặc thiếu bước trung gian khi thực hành.

### Bước 3: Ghi 2 file `-docs-vi.md` & `-docs-en.md` và Phản hồi
- Tạo (hoặc cập nhật nếu đã có) đồng thời `<tên-chủ-đề>-docs-vi.md` và `<tên-chủ-đề>-docs-en.md`.
- Phản hồi ngắn gọn cho người dùng gồm:
  1. Đường dẫn 2 file `-docs-vi.md` và `-docs-en.md` đã tạo.
  2. Cấu trúc các mục chính đã dùng (và có kèm mục Tài liệu tham khảo hay không).
  3. Tóm tắt ngắn những điểm đã làm rõ hoặc bổ sung tối thiểu (nếu có).

## Gợi ý trình bày (Tham khảo linh hoạt, không áp dụng máy móc)

### Bản tiếng Việt (`<tên-chủ-đề>-docs-vi.md`)
```markdown
# <Tên chủ đề>

## 1. Tổng quan
<Đoạn văn ngắn gọn, mạch lạc giải thích chủ đề là gì, ra đời khi nào/bởi ai và giúp giải quyết bài toán gì trong thực tế.>

## 2. Các thành phần chính
<Giới thiệu ngắn cách các thành phần liên kết với nhau, sau đó trình bày từng thành phần kèm chức năng rõ ràng bằng câu văn tự nhiên.>

- **<Thành phần 1>**: <Giải thích rõ thành phần này đóng vai trò/chức năng gì trong hệ thống.>
- **<Thành phần 2>**: <Giải thích rõ chức năng và mối liên hệ với thành phần trước.>

## 3. Cách dùng
### <Quy trình làm việc cốt lõi>
<Dẫn dắt theo trình tự thực tế từ bước đầu đến bước cuối; trong mỗi bước nêu rõ lệnh dùng để làm gì và khi nào cần chạy.>

### <Các thao tác bổ trợ / Xử lý tình huống>
<Trình bày theo nhóm tình huống thực tế (khi kiểm tra, khi có lỗi, khi làm việc nhóm...) hoặc dùng bảng tóm tắt ngắn gọn cho dễ tra cứu.>

## 4. Tài liệu tham khảo
<!-- CHỈ GIỮ MỤC NÀY nếu NOTE.md có nguồn tham khảo hoặc thư mục có file resource.md; nếu không có thì xóa bỏ mục này -->
- [<Tên tài liệu>](<url>) — <Mô tả ngắn>
```

### Bản tiếng Anh (`<tên-chủ-đề>-docs-en.md`)
```markdown
# <Topic Name>

## 1. Overview
<Concise, natural paragraph explaining what it is, when/why it was created, and the core problem it solves.>

## 2. Main Components
<Brief intro on how components fit together, followed by each component and its clear function in natural prose.>

- **<Component 1>**: <Clear explanation of its role and function.>
- **<Component 2>**: <Clear explanation of its function and how it interacts with the rest.>

## 3. Usage
### <Core Workflow>
<Step-by-step practical flow, naturally explaining what each command does and when to use it.>

### <Common Operations & Troubleshooting>
<Grouped by real-world scenarios or summarized in a clean table for quick lookup.>

## 4. References
<!-- ONLY INCLUDE THIS SECTION if NOTE.md has references or resource.md exists; otherwise omit it completely -->
- [<Resource Title>](<url>) — <Brief note>
```
