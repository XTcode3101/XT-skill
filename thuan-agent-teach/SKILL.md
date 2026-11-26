---
name: thuan-agent-teach
description: Tạo hoặc cập nhật file AGENTS.md cho thư mục học tập dựa trên report.md và resource.md, đồng thời hướng dẫn agent giải đáp thắc mắc theo cơ chế tra cứu phân tầng (ưu tiên report.md → lục tìm và đọc sâu trong resource.md / mã nguồn → tìm mới nếu thiếu). Dùng khi người dùng gọi "thuan-agent-teach", yêu cầu tạo AGENTS.md từ report/resource, hoặc nhờ giải đáp thắc mắc trong quá trình học.
---

# Thuan Agent Teach — Tạo `AGENTS.md` & Trợ giảng Kỹ thuật từ `report.md` + `resource.md`

Thiết lập môi trường học tập có chỉ mục rõ ràng thông qua file `AGENTS.md` và vận hành cơ chế hỏi đáp kỹ thuật bám sát nguồn gốc: **tra `report.md` trước → không có thì đào sâu vào `resource.md` và mã nguồn gốc → cập nhật lại kiến thức mới**.

## Cơ chế cốt lõi: Giao thức Tra cứu 3 Tầng (3-Tier Lookup Protocol)

Khi người học đặt câu hỏi hoặc gặp vướng mắc, mọi câu trả lời phải đi theo thứ tự tra cứu nghiêm ngặt sau:

1. **Tầng 1 — Tra trong `report.md` (Kiến thức đã tổng hợp & kiểm chứng)**:
   - Kiểm tra xem câu hỏi đã được giải thích trong `report.md` chưa (Kiến trúc, Code chuẩn, Edge cases, Vận hành).
   - Nếu có: trả lời ngắn gọn, đi thẳng vào câu hỏi và dẫn chiếu đến mục tương ứng trong `report.md` kèm nguồn gốc (`file:line` hoặc link `✅`).
2. **Tầng 2 — Đào sâu vào `resource.md` & Mã nguồn gốc (Khi `report.md` chưa có hoặc chưa đủ sâu)**:
   - Mở `resource.md`, xác định nguồn Tier 1 (Docs), Tier 2 (GitHub Repo / file mã nguồn) hoặc Tier 3 (Blog/Paper) có khả năng chứa câu trả lời.
   - Dùng công cụ đọc file / web (`read_file`, `search_web`, hoặc subagent `code-explorer`, `docs-researcher`) để **mở đọc trực tiếp nguồn đó** (biến `🔎` thành `✅`).
   - Trả lời người học kèm trích dẫn chính xác (`path/to/file:line` hoặc URL) và hỏi xem người học có muốn ghi bổ sung ý mới này vào `report.md` không.
3. **Tầng 3 — Tìm kiếm mở rộng (Khi cả `report.md` và `resource.md` đều chưa có)**:
   - Thực hiện tìm kiếm mới theo đúng thứ tự ưu tiên của `thuan-research` (Docs chính thống → GitHub Repo/Source → Blog phân tích uy tín).
   - Trả lời kèm nhãn `✅`/`🔎`/`⚠️` và đề xuất cập nhật nguồn mới vào `resource.md`.

## Quy trình tạo `AGENTS.md` cho thư mục học tập (Steps)

### Bước 1: Đọc `report.md` và `resource.md`

- Đọc toàn bộ `report.md` và `resource.md` trong thư mục đích (và `../AGENTS.md` ở thư mục cha nếu có để kế thừa quy ước chung mà không lặp lại).
- **Xong khi**: Nắm được phạm vi chủ đề, các mục lớn trong `report.md`, danh sách nguồn/repo local trong `resource.md`, và các câu hỏi mở chưa kiểm chứng.

### Bước 2: Thiết kế Context Pointers (Chỉ mục ngữ cảnh)

Áp dụng nguyên tắc *Context Pointers* (giữ `AGENTS.md` gọn nhẹ để không làm loãng context mỗi lượt chat):

- Không chép nguyên văn toàn bộ `report.md` vào `AGENTS.md`.
- Tóm tắt **Bản đồ kiến thức cốt lõi** (10–20 dòng) và lập **Bảng chỉ mục tra cứu (Context Pointers)**: chỉ rõ câu hỏi loại nào thì agent phải mở đọc phần nào trong `report.md`, nguồn nào trong `resource.md`, hoặc file code nào trong repo local.
- **Xong khi**: Bảng chỉ mục bao phủ toàn bộ các nguồn quan trọng trong `resource.md` và các phần trong `report.md`.

### Bước 3: Ghi file `AGENTS.md`

- Ghi file `AGENTS.md` vào thư mục chủ đề theo đúng khung chuẩn bên dưới.
- **Xong khi**: File `AGENTS.md` chứa đầy đủ: Phạm vi & Mục tiêu học, Bảng Context Pointers (`report.md` + `resource.md` + đường dẫn mã nguồn), Giao thức Tra cứu 3 Tầng khi hỏi đáp, Tóm tắt thiết kế & quy tắc code cốt lõi, và Quy ước an toàn trong thư mục.

## Khung chuẩn của file `AGENTS.md` được tạo ra

```markdown
# AGENTS.md: <Tên chủ đề học tập>

Hướng dẫn cho mọi agent hỗ trợ học tập và hỏi đáp trong thư mục này. (Kế thừa `../AGENTS.md` nếu có).

## 1. Phạm vi & Mục tiêu học

- **Trong phạm vi**: <Tóm tắt ngắn gọn các nội dung cốt lõi của chủ đề>
- **Ngoài phạm vi**: <Những phần thuộc chủ đề khác>
- **Mục tiêu cần nắm vững**:
  - **Thiết kế**: <1 dòng>
  - **Code chuẩn**: <1 dòng>
  - **Vận hành & Edge cases**: <1 dòng>

## 2. Bản đồ Tài liệu & Chỉ mục Tra cứu (Context Pointers)

- **Báo cáo tổng hợp chính**: [`report.md`](./report.md) — <Tóm tắt các mục chính có trong report.md>
- **Danh sách nguồn & link gốc**: [`resource.md`](./resource.md) — <Tóm tắt các nguồn Tier 1, Tier 2, Tier 3 có trong resource.md>
- **Mã nguồn / Repo cục bộ dùng để tra cứu trực tiếp** (nếu có):
  - `<đường-dẫn-repo-hoặc-file>` — <Chứa thành phần gì, khi nào cần mở đọc>

## 3. Giao thức Giải đáp Thắc mắc (Bắt buộc cho Agent)

Khi người học đặt câu hỏi, yêu cầu giải thích sâu hoặc nhờ debug:

1. **Bước 1 — Tra [`report.md`](./report.md) trước**: Nếu đã có trong `report.md`, trả lời ngắn gọn và trích dẫn mục tương ứng kèm nguồn `✅`.
2. **Bước 2 — Không có trong `report.md` → Lục tìm trong [`resource.md`](./resource.md) & Mã nguồn**:
   - Chọn nguồn/file code phù hợp nhất trong `resource.md`, **mở đọc trực tiếp** (`read_file` / `search_web` / `code-explorer`) để lấy câu trả lời chính xác kèm `file:line` hoặc URL (`✅`).
   - Nếu nguồn trong `resource.md` đang là `🔎`, sau khi đọc xong hãy đề xuất đổi thành `✅` và bổ sung kiến thức mới vào `report.md`.
3. **Bước 3 — Không có trong cả `resource.md` → Tìm mới theo chuẩn**:
   - Tìm theo thứ tự: Docs chính thống → README & Source GitHub → Blog kỹ thuật uy tín.
   - Đánh dấu rõ `✅` (đã đọc), `🔎` (mới tìm thấy), `⚠️` (lưu ý version). Không đoán mò.

## 4. Tóm tắt Kiến trúc & Quy tắc Code cốt lõi (Quick Reference)

- <3–6 gạch đầu dòng cô đọng nhất rút từ `report.md` kèm nguồn `✅` để agent luôn nhớ ngay trong context>
- **Lỗi hay gặp (Pitfalls)**: <1–2 dòng nhắc các bẫy quan trọng nhất>

## 5. Câu hỏi mở / Cần kiểm chứng thêm

- <Rút từ mục Câu hỏi mở của `report.md` để agent và người học lưu ý khi thực hành>

## 6. Quy ước làm việc trong thư mục

- Viết bằng **tiếng Việt**, giữ nguyên tên API, lệnh CLI, đường dẫn, thuật ngữ tiếng Anh.
- Đi thẳng vào cơ chế và code, không giảng giải lý thuyết dài dòng.
- Mọi khẳng định kỹ thuật mới khi trả lời phải kèm nguồn và nhãn `✅` / `🔎` / `⚠️`.
```
