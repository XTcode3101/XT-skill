---
name: thuan-blog
description: Chuyển đổi file báo cáo kỹ thuật hoặc ghi chú (report.md hoặc file markdown người dùng cung cấp) thành bài blog công nghệ hấp dẫn, có lối dẫn dắt kể chuyện (storytelling) tự nhiên, giữ nguyên 100% hình ảnh và sơ đồ, bảo toàn cấu trúc các mục gốc và tự động bổ sung phần chào mở đầu cùng phần kết luận nếu thiếu. Dùng khi người dùng gọi "thuan-blog", yêu cầu biến report thành blog công nghệ, hoặc viết bài blog từ report.md.
---

# Thuan Blog — Biến Report Kỹ thuật thành Blog Công nghệ (`blog.md`)

Đọc file báo cáo kỹ thuật hoặc ghi chú (`report.md` hoặc file `.md` được chỉ định) và biên tập thành một bài **blog công nghệ** cuốn hút, có lối dẫn dắt kể chuyện (*tech storytelling*) tự nhiên, vừa sâu sắc về mặt kỹ thuật vừa dễ đọc và truyền cảm hứng.

## Nguyên tắc cốt lõi (Core Rules)

1. **Giữ nguyên 100% hình ảnh & sơ đồ minh họa (Bắt buộc)**:
   - Bảo toàn **toàn bộ thẻ ảnh** có trong file gốc, giữ nguyên định dạng gốc (cả cú pháp Obsidian `![[Pasted image ...png]]` lẫn chuẩn Markdown `![alt](path)`). Tuyệt đối không bỏ sót ảnh, không tự ý đổi tên file hay làm hỏng đường dẫn ảnh.
   - Giữ lại các sơ đồ `mermaid`, bảng so sánh và đoạn code quan trọng trong report.
   - **Dẫn dắt quanh hình ảnh**: Không đặt ảnh trơ trọi. Trước hoặc sau mỗi hình ảnh / sơ đồ, hãy viết 1–2 câu dẫn dắt tự nhiên để kết nối hình ảnh với mạch truyện (ví dụ: *"Hình minh họa dưới đây cho thấy toàn cảnh cách hệ thống xử lý..."*, *"Nhìn vào sơ đồ luồng này, ta có thể thấy rõ 4 bước..."*).

2. **Giữ format các mục gốc — Bổ sung phần Chào mở đầu & Kết luận nếu thiếu**:
   - **Bảo toàn cấu trúc mục**: Giữ nguyên hệ thống các mục/tiểu mục nội dung chính và trình tự triển khai của bản report gốc để không làm mất mạch kiến thức mà tác giả đã dày công sắp xếp. Có thể tinh chỉnh câu chữ tiêu đề cho mượt mà, giàu tính gợi mở hơn theo phong cách blog nhưng phải giữ đúng ý và khung mục của bản gốc.
   - **Luôn có phần Chào hỏi & Giới thiệu nhanh (Mở đầu)**: Nếu bản report gốc vào thẳng nội dung mà thiếu phần mở bài, hãy bắt đầu bài blog bằng **1 đoạn ngắn gọn** gồm: lời chào thân thiện tới độc giả, giới thiệu công nghệ/sản phẩm đó do ai (tác giả/tổ chức nào) phát triển, ra đời vào thời điểm nào, và nêu thật ngắn gọn lợi ích tổng quát của nó (1–2 câu). **Tuyệt đối không** lấy ý của mục *Đặt vấn đề* đưa lên mở đầu để tránh trùng lặp nội dung giữa phần Mở đầu và mục đầu tiên của bài.
   - **Luôn có phần Kết luận (Đóng bài)**: Nếu bản report gốc kết thúc đột ngột ở mục kỹ thuật cuối cùng, hãy bổ sung mục **Kết luận / Lời kết** để đúc kết lại bức tranh chung, nêu bật giá trị cốt lõi của công nghệ đó và gửi lời chào/câu hỏi gợi mở thảo luận tới độc giả.

3. **Văn phong dẫn dắt kể chuyện (Tech Storytelling)**:
   - **Kể chuyện công nghệ**: Chuyển hóa các gạch đầu dòng khô khan hoặc câu ghi chú rời rạc thành mạch văn kể chuyện có mở, có thắt nút (vấn đề phát sinh, giới hạn của cách làm cũ), có mở nút (cơ chế giải quyết thông minh của hệ thống mới) và có liên hệ thực tế.
   - **Cầu nối chuyển mục mượt mà**: Giữa các mục phải có câu chuyển ý tự nhiên để người đọc cảm thấy đang đi theo một hành trình khám phá liền mạch (ví dụ: *"Hiểu được bài toán là vậy, nhưng bên dưới nắp ca-pô, hệ thống lưu trữ dữ liệu thế nào để không bị nghẽn I/O?"*, *"Lưu trữ an toàn mới chỉ là một nửa câu chuyện. Điều gì sẽ xảy ra khi tiến trình bất ngờ bị crash giữa chừng?"*).
   - **Giữ trọn độ sâu kỹ thuật, loại bỏ ký hiệu nháp**: Bảo toàn đầy đủ các chi tiết đắt giá (cơ chế, tên hàm, tham số như `requestId`, `persistWithinMs`, `replay: "unsafe"`...). Đồng thời dọn sạch các ký hiệu đánh dấu nội bộ của bản nháp/report (như nhãn `✅`, `🔎`, `⚠️`, hoặc các dòng ghi chú đường dẫn ổ đĩa cá nhân `C:\Users\...`) để bài viết hoàn chỉnh như một bài blog xuất bản thật.

## Quy trình thực hiện (Steps)

### Bước 1: Đọc nguồn & Kiểm kê hình ảnh, cấu trúc mục
- Đọc toàn bộ file nguồn (`report.md` hoặc file người dùng chỉ định).
- Lập danh sách kiểm kê:
  1. **Tất cả các hình ảnh** (`![[...]]`, `![...](...)`) và sơ đồ `mermaid` xuất hiện trong bài (đếm số lượng và vị trí từng mục).
  2. **Danh sách các mục hiện có** trong report và kiểm tra xem đã có phần Chào mở đầu và phần Kết luận chưa.

### Bước 2: Biên tập theo mạch kể chuyện (Storytelling)
- **Mở bài (Chào & Giới thiệu ngắn gọn)**: Viết 1 đoạn ngắn chào độc giả, giới thiệu nhanh công nghệ/sản phẩm của ai phát triển, thời điểm phát triển/ra mắt và 1–2 câu tóm gọn lợi ích cốt lõi (không làm trùng ý với phần Đặt vấn đề).
- **Thân bài (Theo đúng format các mục gốc)**:
  - Đi lần lượt qua từng mục của report gốc.
  - Biến các ý gạch đầu dòng thành đoạn văn kết hợp bullet sáng sủa, có lời dẫn trước và lời đúc kết sau.
  - Đặt toàn bộ ảnh và sơ đồ `mermaid` vào đúng vị trí tương ứng như bản gốc, kèm lời bình/giải thích mượt mà.
- **Kết bài (Tổng kết & Chào kết)**: Tóm lược 3–4 điểm sáng giá nhất mà người đọc đọng lại sau bài viết, kèm lời kết thân thiện.

### Bước 3: Kiểm tra chéo & Lưu file Blog
- **Đối chiếu trước khi lưu**:
  - Đếm lại số lượng ảnh và sơ đồ `mermaid` trong bài blog: phải khớp **100%** với file report gốc.
  - Kiểm tra cấu trúc các mục: đầy đủ các mục của bản gốc + phần Mở đầu (Chào hỏi) + phần Kết luận.
- **Lưu file**: Mặc định lưu thành file `blog.md` (hoặc `<tên-file-gốc>-blog.md` nếu người dùng chỉ định) **ngay trong cùng thư mục với file report gốc** để toàn bộ đường dẫn ảnh tương đối hoạt động chính xác.

## Khung trình bày chuẩn của Bài Blog (`blog.md`)

```markdown
# <Tiêu đề Blog hấp dẫn, nêu bật câu chuyện & công nghệ cốt lõi>

Chào anh em yêu công nghệ! <Lời chào thân thiện + Giới thiệu ngắn gọn công nghệ/sản phẩm của ai phát triển, ra mắt/phát triển lúc nào và 1–2 câu tóm gọn lợi ích cốt lõi của nó (tuyệt đối không viết trùng ý với mục Đặt vấn đề bên dưới).>

---

### <Mục 1 theo format gốc — ví dụ: Đặt vấn đề / Bài toán khởi nguồn>

<Dẫn dắt câu chuyện dựa trên các ý của mục 1 trong report. Biến các gạch đầu dòng rời rạc thành lời kể mạch lạc, giải thích vì sao công nghệ này ra đời.>

![[Pasted image ...png]]
*<Câu dẫn hoặc chú thích ngắn kết nối hình ảnh với nội dung đang kể>*

<Tiếp tục phân tích các ý cốt lõi và ví dụ thực tế trong mục 1 bằng giọng văn gần gũi, dễ hình dung.>

### <Mục 2 theo format gốc — ví dụ: Cơ chế hoạt động / Kiến trúc lưu trữ>

<Câu chuyển ý mượt mà từ mục 1 sang mục 2.>

![[Pasted image ...png]]

<Giải thích sâu cơ chế kỹ thuật (so sánh cách làm cũ vs cách làm mới, các thành phần bên trong, thông số kỹ thuật) bằng ngôn từ sắc sảo, rõ ràng, không máy móc.>

### <Mục 3...N theo đúng thứ tự và format của report gốc>

<Giữ nguyên sơ đồ Mermaid, bảng biểu và toàn bộ hình ảnh ở các mục tiếp theo, kèm lời dẫn chuyện xuyên suốt từ đầu đến cuối.>

---

### Lời kết

<Tổng kết lại bức tranh toàn cảnh: công nghệ này giải quyết triệt để vấn đề gì, khi nào anh em nên áp dụng, và lời chào kết bài thân thiện kèm câu hỏi mở để giao lưu với người đọc.>
```
