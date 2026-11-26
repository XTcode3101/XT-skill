---
name: thuan-post-blog
description: Chuyển đổi 1 file bài viết blog (blog.md hoặc file markdown bất kỳ) sang đúng định dạng chuẩn của Jekyll Chirpy (YYYY-MM-DD-slug.md), tự động phân tích nội dung để gắn categories (1-2 cấp), tags, bật math/mermaid nếu có, chuẩn hóa hình ảnh (chuyển cú pháp Obsidian ![[...]] sang Markdown chuẩn và copy toàn bộ ảnh vào thư mục chung assets/img/posts/) rồi lưu trực tiếp vào thư mục _posts/ của blog. Dùng khi người dùng gọi "thuan-post-blog", yêu cầu chuẩn hóa file blog để đăng lên Jekyll Chirpy, hoặc tự gắn tag/category cho bài blog.
---

# Thuan Post Blog — Chuẩn hóa & Xuất bản bài Blog lên Jekyll Chirpy

Skill này nhận đầu vào là một file bài viết Markdown (ví dụ `blog.md` tạo từ `thuan-blog`, hoặc bất kỳ file `.md` nào người dùng chỉ định) và biến nó thành file bài viết chuẩn 100% của **Jekyll Chirpy**, sẵn sàng đăng lên GitHub Pages (`XTcode3101.github.io`).

---

## Nguyên tắc cốt lõi (Core Rules)

1. **Giữ nguyên 100% nội dung bài viết**:
   - Tuyệt đối không cắt xén, không tóm tắt hay làm thay đổi văn phong của bài blog gốc.
   - Chỉ xử lý **3 phần kỹ thuật** để tương thích với Jekyll Chirpy:
     1. Tạo **YAML Front Matter** ở đầu bài và bỏ dòng `# Tiêu đề H1` đầu tiên trong thân bài (vì Chirpy đã dùng trường `title:` trong Front Matter làm tiêu đề H1, nếu để lại sẽ bị lặp 2 tiêu đề H1).
     2. Chuyển đổi thẻ ảnh Obsidian (`![[ten-anh.png]]`) sang chuẩn Markdown (`![Mô tả ảnh](ten-anh.png)`) và copy toàn bộ file ảnh vào **1 thư mục chung duy nhất** là `assets/img/posts/` của repo blog (không chia thư mục con theo từng bài).
     3. Chuẩn hóa cấp độ Heading (nếu bài dùng `###` làm mục lớn nhất mà không có `##`, hãy nâng cấp đồng bộ `###` → `##`, `####` → `###` để cột Mục lục TOC bên phải của Chirpy hiển thị đẹp và đúng chuẩn).

2. **Tự động phân tích nội dung để gắn `categories` và `tags` thông minh**:
   - **`categories: [Chuyên mục cha, Chuyên mục con]`** (Tối đa 2 phần tử):
     - Dựa vào chủ đề bài viết để phân loại theo cây thư mục 2 cấp chuẩn kỹ thuật.
     - Ví dụ gợi ý hệ thống Category chuẩn:
       - `[AI & Agent, Coding Agent]`, `[AI & Agent, LLM]`, `[AI & Agent, MCP & Tools]`
       - `[Backend, System Design]`, `[Backend, Database]`, `[Backend, Node.js]`
       - `[DevOps, Docker & K8s]`, `[DevOps, CI-CD]`
       - `[Frontend, Web Architecture]`, `[Programming, Algorithms]`
     - Trước khi chốt, có thể kiểm tra nhanh các bài cũ trong `_posts/` để ưu tiên tái sử dụng tên `Chuyên mục cha` đã có giúp cây thư mục đồng nhất.
   - **`tags: [tag1, tag2, tag3, ...]`** (Từ 3 đến 6 tags):
     - Luôn viết bằng **chữ thường (lowercase)**, dùng dấu gạch ngang `-` nếu tag có nhiều từ (ví dụ: `[paseo, ai-agent, daemon, websocket, architecture]`).
     - Trích xuất đúng các từ khóa công nghệ, tên công cụ, giao thức, hoặc khái niệm cốt lõi xuất hiện trong bài.

3. **Tự động nhận diện tính năng kỹ thuật (`math`, `mermaid`, `media_subpath`)**:
   - Nếu trong bài có khối ```` ```mermaid ````: Tự động bật `mermaid: true`.
   - Nếu trong bài có công thức toán LaTeX (`$...$` hoặc `$$...$$`): Tự động bật `math: true`.
   - Luôn bật `toc: true` để hiển thị mục lục bên phải.
   - Nếu bài có hình ảnh cục bộ: Tự động khai báo cố định `media_subpath: /assets/img/posts/` trong Front Matter và copy toàn bộ ảnh từ thư mục bài gốc sang thư mục chung `XTcode3101.github.io/assets/img/posts/`.

---

## Quy trình thực hiện (Steps)

### Bước 1: Đọc file nguồn & Kiểm tra repo Blog
1. Đọc toàn bộ nội dung file blog nguồn mà người dùng chỉ định.
2. **Đường dẫn Repo Blog mặc định (Cố định)**:
   - Luôn mặc định sử dụng repo blog tại: `c:\Users\thuan\OneDrive\Documents\Blog\XTcode3101.github.io` (trừ khi người dùng chỉ định rõ một đường dẫn repo blog khác).
   - Thư mục lưu bài viết đầu ra: `c:\Users\thuan\OneDrive\Documents\Blog\XTcode3101.github.io\_posts\`
   - Thư mục lưu ảnh chung: `c:\Users\thuan\OneDrive\Documents\Blog\XTcode3101.github.io\assets\img\posts\`
   - Lưu ý: Dù người dùng đang mở workspace ở thư mục học tập (`Study/...`) hay bất kỳ đâu, chỉ cần gọi `/thuan-post-blog <file>`, skill phải tự động xuất bản bài vào đúng thư mục `_posts/` và ảnh vào `assets/img/posts/` của repo trên mà không cần hỏi lại.
3. Liệt kê nhanh các bài viết đã có trong `_posts/` để nắm hệ thống `categories` và `tags` đang dùng.

### Bước 2: Trích xuất Metadata & Tạo Slug
1. **Tiêu đề (`title`)**: Lấy từ dòng `# Tiêu đề` đầu tiên của bài viết (hoặc tạo tiêu đề hấp dẫn sát nội dung nếu file gốc chưa có `# Tiêu đề`).
2. **Mô tả ngắn (`description`)**: Tóm tắt 1 câu ngắn gọn (khoảng 100–150 ký tự) nêu bật nội dung chính của bài viết để tối ưu SEO và hiển thị đoạn trích (excerpt) ngoài trang chủ Chirpy.
3. **Slug tên file**: Chuyển tiêu đề (hoặc tên chủ đề chính) thành chuỗi không dấu, chữ thường, nối bằng dấu gạch ngang `-`, ngắn gọn, súc tích.
   - Định dạng tên file đích: `YYYY-MM-DD-<slug>.md` (lấy ngày hiện tại theo múi giờ `+0700`, trừ khi người dùng chỉ định ngày khác).
4. **Categories & Tags**: Tự động phân tích nội dung bài để chọn `[Category Cha, Category Con]` và danh sách 3–6 `tags` chữ thường chuẩn xác nhất.

### Bước 3: Xử lý Hình ảnh & Nội dung Markdown
1. **Xử lý hình ảnh (Nếu có)**:
   - Tìm toàn bộ thẻ ảnh trong bài: cả dạng Obsidian `![[image.png]]` (hoặc `![[image.png|caption]]`) và dạng Markdown `![alt](path)`.
   - Nếu là ảnh cục bộ (nằm cùng thư mục với file nguồn, trong vault Obsidian, hoặc đã nằm sẵn trong `assets/img/posts/`):
     - Đảm bảo thư mục chung `assets/img/posts/` tồn tại trong repo `XTcode3101.github.io`.
     - Copy toàn bộ file ảnh đó vào `assets/img/posts/` (nếu tên file ảnh có khoảng trắng như `Pasted image 2026...png`, hãy đổi tên file sang dạng chuẩn không khoảng trắng như `pasted-image-2026...png` hoặc giữ timestamp để không bao giờ trùng tên giữa các bài viết, tránh lỗi URL `%20`).
     - Thêm dòng cố định `media_subpath: /assets/img/posts/` vào Front Matter.
     - Chuyển tất cả thẻ ảnh trong bài về chuẩn Markdown gọn đẹp: `![Mô tả ảnh sát ngữ cảnh](ten-file-anh-da-chuan-hoa.png)`.
2. **Xử lý Heading & Front Matter**:
   - Xóa dòng `# <Tiêu đề>` đầu tiên ở đầu bài (đã đưa vào `title:` của Front Matter).
   - Kiểm tra hệ thống Heading: Trong Chirpy, các mục chính của bài viết nên bắt đầu từ `##` (H2), mục con là `###` (H3). Nếu bài gốc dùng `###` làm cấp mục lớn nhất (như mẫu của `thuan-blog`), hãy nâng `###` lên `##` và `####` lên `###` để Mục lục (TOC) của Chirpy nhận diện đầy đủ.

### Bước 4: Ghi file vào `_posts/` & Báo cáo kết quả
1. Lưu file hoàn chỉnh vào `XTcode3101.github.io/_posts/YYYY-MM-DD-<slug>.md` (nếu file nguồn là một bản nháp tạm như `Untitled.md` nằm sẵn trong `_posts/`, hãy xóa file nháp tạm đó sau khi đã tạo file chuẩn để không bị trùng lặp bài viết).
2. Thông báo tóm tắt cho người dùng:
   - Đường dẫn file bài viết vừa tạo trong `_posts/`.
   - `Categories` và `Tags` đã tự động gắn.
   - Số lượng ảnh đã copy vào `assets/img/posts/` (nếu có).
   - Nhắc lệnh Git hoặc hỏi người dùng có muốn `git commit` & `git push` lên blog luôn không.

---

## Mẫu định dạng chuẩn đầu ra (`_posts/YYYY-MM-DD-<slug>.md`)

```markdown
---
title: "<Tiêu đề bài viết>"
description: "<1 câu tóm tắt hấp dẫn hiển thị ngoài trang chủ và thẻ SEO>"
date: YYYY-MM-DD HH:MM:SS +0700
categories: [<Chuyên mục cha>, <Chuyên mục con>]
tags: [<tag-1>, <tag-2>, <tag-3>, <tag-4>]
pin: false
toc: true
math: <true nếu bài có LaTeX, bỏ dòng này hoặc để false nếu không có>
mermaid: <true nếu bài có sơ đồ Mermaid, bỏ dòng này hoặc để false nếu không có>
media_subpath: /assets/img/posts/ # Chỉ thêm dòng này khi bài có ảnh cục bộ
---

Chào anh em yêu công nghệ! <Đoạn mở đầu bài viết...>

---

## <Mục lớn 1 (H2)>

<Nội dung dẫn dắt...>

![Mô tả hình ảnh](hinh-minh-hoa-1.png)
*<Chú thích ảnh nếu có>*

### <Tiểu mục 1.1 (H3)>

<Nội dung chi tiết...>

---

## Lời kết

<Nội dung kết bài...>
```
