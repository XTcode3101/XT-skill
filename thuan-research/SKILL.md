---
name: thuan-research
description: Tìm kiếm, chấm điểm và chọn lọc tài liệu kỹ thuật trên mạng hoặc cục bộ về một chủ đề theo thứ tự ưu tiên (Web/Docs chính thống → README & mã nguồn GitHub → Blog kỹ thuật uy tín), lưu thành file resource.md. Dùng khi người dùng gọi "thuan-research", yêu cầu tìm tài liệu tham khảo chọn lọc, gom link học tập, hoặc lập file resource.md cho một chủ đề.
---

# Thuan Research — Thu thập & Chọn lọc Tài liệu Chuẩn (`resource.md`)

Tìm kiếm có chọn lọc các nguồn tài liệu chất lượng cao nhất cho chủ đề người dùng yêu cầu và ghi kết quả vào `resource.md` (hoặc đường dẫn người dùng chỉ định). Mục tiêu là **độ tin cậy và mật độ kỹ thuật cao**, chỉ giữ các nguồn giải quyết trực tiếp câu hỏi kỹ thuật.

## Thứ bậc ưu tiên nguồn & Phân bổ tài liệu

### 1. Phân bổ theo 2 nhóm kiến thức
Mỗi chủ đề tìm kiếm và chọn lọc đủ **2 loại tài liệu**:
- **Tài liệu tổng quan, cơ bản về kiến thức**: tầm **2–3 bài** (nắm bài toán, khái niệm nền tảng, kiến trúc tổng thể).
- **Tài liệu chi tiết, chuyên sâu**: tầm **3–5 bài** (API/CLI reference, cơ chế bên trong, mã nguồn cốt lõi, best practices, so sánh/migration).

### 2. Thứ tự ưu tiên nguồn (Source Tiers)
Thu thập và xếp hạng nguồn nghiêm ngặt theo thứ tự: **Docs chuẩn → GitHub (tách `README.md` + link GitHub) → Tutorial thực hành uy tín → Blog phân tích chuyên sâu / Paper & Cộng đồng**:

1. **Tier 1 — Docs & Spec chuẩn (Trọng số cao nhất)**:
   - Tài liệu chính thức của dự án, API reference, RFC/Spec, CHANGELOG/release notes, architecture/design docs chính chủ.
2. **Tier 2 — GitHub Repository & Mã nguồn (Tách `README` + link GitHub)**:
   - Repo chính thức của dự án hoặc repo tham khảo chuẩn (canonical implementation).
   - Luôn **tách riêng**: link `README.md` (nắm tổng quan & quickstart) và **link GitHub repo + đường dẫn file/thư mục mã nguồn cốt lõi** cài đặt tính năng đang tìm (ví dụ: `src/core/...`).
3. **Tier 3 — Tutorial thực hành uy tín (Ưu tiên trên blog cá nhân)**:
   - Hướng dẫn thực hành từng bước có code/cấu hình chạy được từ tài liệu chính thức, workshop chính chủ có repo kèm theo, hoặc lab thực hành uy tín.
4. **Tier 4 — Blog phân tích kỹ thuật uy tín, Paper & Tín hiệu cộng đồng**:
   - **Blog / Paper**: Engineering blog của các đội ngũ kỹ thuật lớn (Anthropic, OpenAI, Cloudflare, Stripe, Vercel, Uber...), chuyên gia thực chiến có tên tuổi (Simon Willison, Martin Fowler, Lilian Weng, Julia Evans, Chip Huyen, Eugene Yan...), hoặc paper gốc (arXiv) / technical report.
   - **Cộng đồng**: GitHub Issues/Discussions/PRs giải thích edge cases, hoặc thảo luận chuyên sâu trên Hacker News.
   - Loại bỏ hoàn toàn link YouTube, bài SEO, listicle tổng hợp bề nổi, bài không rõ tác giả/ngày đăng hoặc bài viết lại từ docs.

## Nhãn kiểm chứng bắt buộc (Verification Markers)

Mỗi nguồn đưa vào `resource.md` phải gắn đúng 1 trong các nhãn sau:

- `✅` **Đã mở và đọc xác thực**: Agent đã trực tiếp đọc nội dung trang/file mã nguồn và xác nhận có chứa thông tin kỹ thuật cần tìm.
- `🔎` **Mới qua tìm kiếm**: Thấy qua kết quả search, tiêu đề/snippet khớp và nguồn uy tín nhưng chưa đọc toàn văn.
- `⚠️` **Cần lưu ý phiên bản/thời điểm**: Nguồn tốt nhưng viết cho phiên bản cũ hoặc API đang thay đổi nhanh (ghi rõ version/năm).

## Quy trình thực hiện (Steps)

### Bước 1: Xác định câu hỏi cốt lõi & Phân tách hướng tìm

Từ yêu cầu của người dùng, tách thành 3–5 câu hỏi kỹ thuật cụ thể cần trả lời. Sắp xếp theo thứ tự **tổng quan → chi tiết** (để `thuan-report` viết theo cùng trình tự):

(1) Hệ thống dùng để làm gì? (2) Gồm những thành phần chính nào? (3) Cơ chế/API/code từng thành phần và edge cases? (4) Vận hành thế nào? (5) So với kiến trúc cũ / phiên bản trước / lựa chọn liền kề / hướng tương lai thì khác gì?

- Với câu (5) bắt buộc tìm thêm: changelog / what's-new / migration guide (cũ → nay), trang so sánh hoặc công nghệ liền kề (hiện tại), roadmap / draft spec / issue mở (tương lai). Các nguồn này thuộc Tier 1 hoặc Tier 2.
- **Xong khi**: Có danh sách câu hỏi đích rõ ràng để dẫn đường cho việc tìm kiếm.

### Bước 2: Tìm kiếm đa luồng theo Tier

- Nếu môi trường có sẵn subagent (`docs-researcher`, `trend-scout`, `code-explorer`, `paper-analyst`), giao việc song song theo từng Tier kèm brief rõ ràng. Nếu không, tự thực hiện bằng công cụ tìm kiếm web và đọc file cục bộ.
- Với mỗi công nghệ/thư viện, **bắt buộc tìm repo GitHub gốc** (hoặc repo mẫu chuẩn) và xác định các file mã nguồn quan trọng nhất liên quan đến chủ đề.
- Mở đọc trực tiếp (`✅`) tối thiểu 3–5 nguồn quan trọng nhất ở Tier 1 và Tier 2 để xác nhận chất lượng trước khi đưa vào danh sách.
- **Xong khi**: Mỗi câu hỏi kỹ thuật ở Bước 1 có ít nhất 1 nguồn Tier 1 hoặc Tier 2 trả lời trực tiếp.

### Bước 3: Lọc gắt & Chấm điểm chất lượng

Loại bỏ mọi link trùng lặp hoặc chỉ nói lý thuyết chung chung. Chọn lọc giữ lại **2–3 bài tổng quan/cơ bản** và **3–5 bài chi tiết/chuyên sâu** (có thể kèm 1–3 tutorial thực hành uy tín nếu có), thỏa mãn ít nhất một trong các tiêu chí:

- Giải thích cơ chế bên trong (internals / architecture) mà chỗ khác không nói.
- Có code thật, chữ ký hàm, cấu hình chuẩn hoặc ví dụ chạy được.
- Chỉ ra lỗi ngầm (pitfalls), giới hạn hiệu năng hoặc bài học vận hành thực tế.
- **Xong khi**: Mọi nguồn còn lại đều giải thích được rõ lý do vì sao người học cần đọc nó.

### Bước 4: Ghi file `resource.md`

Ghi kết quả vào `resource.md` trong thư mục làm việc hiện tại (hoặc thư mục chủ đề tương ứng) theo đúng định dạng chuẩn bên dưới. Viết bằng **tiếng Việt**, giữ nguyên thuật ngữ, tên API, đường dẫn và lệnh gốc bằng tiếng Anh.

- **Xong khi**: File `resource.md` đã được lưu trên đĩa, đầy đủ nhãn `✅`/`🔎`/`⚠️`, có phiên bản/thời điểm và mục "Câu hỏi cần khai thác" cho từng nguồn.

## Định dạng chuẩn của `resource.md`

```markdown
# Tài liệu tham khảo: <Tên chủ đề>

- **Mục tiêu tìm hiểu**: <1–2 câu tóm tắt những gì cần nắm vững>
- **Phạm vi & Phiên bản**: <Tên công nghệ, phiên bản đang xét, ngày cập nhật>

## 1. Docs & Spec chính thống (Tier 1)

- [✅/🔎/⚠️] **[Tên tài liệu](<URL hoặc đường dẫn>)** *(Nhóm: Tổng quan / Chi tiết — Phiên bản / Thời điểm)*
  - **Nội dung chính**: <1–2 câu mô tả thẳng các mục/API quan trọng trong tài liệu này>
  - **Cần đọc để lấy**: <Cơ chế, hợp đồng API, hoặc quy tắc cụ thể nào?>

## 2. GitHub Repo & Mã nguồn cốt lõi (Tier 2)

- [✅/🔎/⚠️] **[owner/repo](<URL GitHub hoặc đường dẫn local>)** *(Commit/Tag/Version)*
  - **Vai trò**: <Repo chính thức / Repo mẫu tham khảo (canonical sample)>
  - **README tổng quan**: [README.md](<URL hoặc đường dẫn tới README.md>) — <Tóm tắt phần cài đặt/quickstart/kiến trúc trong README>
  - **Mã nguồn cốt lõi cần đọc (Chi tiết)**:
    - `path/to/file1.ts` — <Chứa logic gì, hàm nào quan trọng>
    - `path/to/file2.ts` — <Chứa logic gì, hàm nào quan trọng>

## 3. Tutorial thực hành uy tín (Tier 3)

- [✅/🔎/⚠️] **[Tiêu đề Tutorial / Workshop](<URL>)** — *<Tác giả / Nguồn> (<Năm>)* *(Nhóm: Tổng quan / Chi tiết)*
  - **Phạm vi**: <Hướng dẫn thực hành từng bước chủ đề gì, có repo/cấu hình chạy được nào>

## 4. Blog phân tích chuyên sâu, Paper & Thảo luận cộng đồng (Tier 4 - Nếu có)

- [✅/🔎/⚠️] **[Tiêu đề bài viết](<URL>)** — *<Tác giả / Tổ chức> (<Năm/Tháng>)* *(Nhóm: Tổng quan / Chi tiết)*
  - **Giá trị cốt lõi**: <Bài này phân tích sâu trade-off, kiến trúc hay kinh nghiệm thực chiến gì mà docs chính thức không nói?>
- [✅/🔎/⚠️] **[Tiêu đề Issue/PR/Thảo luận](<URL>)**
  - **Vấn đề thực tế**: <Edge case, bug ngầm hoặc cách workaround>

## 5. Lộ trình đọc gợi ý (Đầu vào cho `thuan-report`)

- **Tài liệu nên đọc nhất (tối đa 3 mục theo đúng vai trò — thiếu vai trò nào thì bỏ qua, không ghi gượng)**:
  - **Tổng quan**: [<Tên tài liệu tổng quan>](<URL>)
  - **Chi tiết**: [<Tên tài liệu chi tiết / cơ chế / API>](<URL>)
  - **Thực hành / Vận hành / Cách dùng**: [<Tên tutorial / hướng dẫn vận hành>](<URL>)

1. **Đọc trước để nắm khung (tổng quan → chi tiết)**: <Chỉ tên 1–2 nguồn cho "dùng để làm gì" và "gồm thành phần nào">
   - **Đọc để so sánh cũ / nay / tương lai**: <what's-new, migration guide, roadmap, trang so sánh>.
2. **Đọc để nắm code chuẩn**: <Chỉ tên file code / docs API>
3. **Các câu hỏi trọng tâm cần tổng hợp vào `report.md`**:
   - <Câu hỏi 1>
   - <Câu hỏi 2>
   - <Câu hỏi 3>
```
