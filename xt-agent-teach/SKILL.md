---
name: xt-agent-teach
description: 'Dùng khi người dùng gọi "xt-agent-teach", muốn tạo hoặc cập nhật AGENTS.md cho thư mục học tập đã có report.md và resource.md, hoặc hỏi thắc mắc, nhờ giải thích sâu, nhờ debug trong lúc học một chủ đề.'
---

# XT Agent Teach — Tạo `AGENTS.md` & Trợ giảng Kỹ thuật từ `report.md` + `resource.md`

Thiết lập môi trường học có chỉ mục rõ ràng qua file `AGENTS.md`, và trả lời câu hỏi bám sát nguồn gốc.

`report.md` (do `xt-report` viết) là bản **tổng quan ngắn để nắm mindset**, mục 7 của nó đề xuất **2–3 tài liệu "Đọc tiếp"** cho chi tiết. Vì vậy câu hỏi về *ý tưởng, kiến trúc* thường trả lời được từ `report.md`; câu hỏi về *API, code, edge case* thường phải đi tiếp sang các tài liệu "Đọc tiếp", `resource.md` và mã nguồn.

## Cơ chế cốt lõi: Giao thức Tra cứu 4 Tầng

Mọi câu trả lời đi theo thứ tự sau, dừng ở tầng đầu tiên trả lời được đầy đủ:

1. **Tầng 1 — `report.md` (mindset đã tổng hợp)**: câu hỏi về bài toán, nguyên lý, thành phần, luồng chạy, so sánh. Có thì trả lời ngắn, dẫn chiếu mục tương ứng (ví dụ "report §2") kèm nguồn ✅.
2. **Tầng 2 — Tài liệu "Đọc tiếp" trong `report.md` §7**: câu hỏi chi tiết mà report chỉ lướt. Mở đọc trực tiếp đúng phần được chỉ ở "Đọc phần nào", trả lời kèm URL hoặc `path:line` ✅, và chỉ cho người học đoạn nào trong tài liệu đó nên đọc kỹ.
3. **Tầng 3 — `resource.md` & mã nguồn local**: khi 2–3 tài liệu kia không đủ. Chọn nguồn Tier 1/2 phù hợp trong `resource.md` hoặc file code trong repo local, mở đọc trực tiếp (Read/Grep, hoặc subagent `code-explorer`, `docs-researcher`), trả lời kèm trích dẫn chính xác. Nguồn đang `🔎` thì sau khi đọc đề xuất đổi thành `✅`.
4. **Tầng 4 — Tìm kiếm mở rộng**: khi tất cả nguồn trên đều không có. Tìm theo thứ tự của `xt-research` (Docs chính thống → GitHub README/Source → Blog kỹ thuật uy tín), gắn nhãn `✅`/`🔎`/`⚠️`, và đề xuất thêm nguồn mới vào `resource.md`.

**Cập nhật kiến thức sau khi trả lời** (hỏi người học trước khi sửa file):
- Ý mới làm thay đổi *mindset* (nguyên lý, thành phần, bẫy lớn) → đề xuất bổ sung vào `report.md`, giữ nó vẫn ngắn.
- Ý mới là *chi tiết* (API, tham số, edge case) → không nhồi vào `report.md`; đề xuất ghi con trỏ `file:line`/URL vào bảng Context Pointers của `AGENTS.md` hoặc vào `resource.md`.

## Quy trình tạo `AGENTS.md` cho thư mục học tập

### Bước 1: Đọc `report.md` và `resource.md`

- Đọc toàn bộ `report.md`, `resource.md` trong thư mục đích, và `../AGENTS.md` ở thư mục cha nếu có (kế thừa quy ước chung, không lặp lại).
- **Xong khi**: nắm được phạm vi chủ đề, mindset và các mục của `report.md`, 2–3 tài liệu "Đọc tiếp", danh sách nguồn/repo local trong `resource.md`, và các câu hỏi mở.

### Bước 2: Thiết kế Context Pointers

Giữ `AGENTS.md` gọn để không làm loãng context mỗi lượt chat:

- Không chép nguyên văn `report.md` vào `AGENTS.md`.
- Lập **bảng chỉ mục**: loại câu hỏi nào → mục nào trong `report.md` → phần nào trong tài liệu "Đọc tiếp" → file code / nguồn nào trong `resource.md`.
- **Xong khi**: bảng phủ mọi mục của `report.md`, cả 2–3 tài liệu "Đọc tiếp", và các nguồn/repo quan trọng trong `resource.md`.

### Bước 3: Ghi file `AGENTS.md`

- Ghi vào thư mục chủ đề theo khung dưới.
- **Xong khi**: `AGENTS.md` có đủ Phạm vi & Mục tiêu, Lộ trình đọc, Bảng Context Pointers, Giao thức tra cứu 4 tầng, Quick Reference, Câu hỏi mở và Quy ước.

## Khung `AGENTS.md`

```markdown
# AGENTS.md: <Tên chủ đề học tập>

Hướng dẫn cho mọi agent hỗ trợ học tập và hỏi đáp trong thư mục này. (Kế thừa `../AGENTS.md` nếu có.)

## 1. Phạm vi & Mục tiêu học

- **Trong phạm vi**: <tóm tắt ngắn nội dung cốt lõi>
- **Ngoài phạm vi**: <phần thuộc chủ đề khác>
- **Mục tiêu**:
  - **Mindset**: <1 dòng: người học phải nghĩ về chủ đề thế nào>
  - **Chi tiết cần đọc thêm**: <1 dòng: API/code nào sẽ học từ tài liệu "Đọc tiếp">
  - **Thực hành & Edge cases**: <1 dòng>

## 2. Lộ trình đọc

1. [`report.md`](./report.md) — tổng quan, ~10–15 phút.
2. <Tài liệu "Đọc tiếp" 1> — <đọc phần nào, để làm gì>
3. <Tài liệu "Đọc tiếp" 2> — <...>
4. <Tài liệu "Đọc tiếp" 3, nếu có>

## 3. Bảng Context Pointers

| Loại câu hỏi | `report.md` | Tài liệu "Đọc tiếp" (phần) | Code / nguồn khác (`resource.md`) |
|---|---|---|---|
| <ví dụ: thành phần X làm gì> | §3 | <Doc 1 — mục ...> | `<path/to/file:line>` |

- **Danh sách nguồn đầy đủ**: [`resource.md`](./resource.md) — <tóm tắt Tier 1/2/3/4>
- **Repo / mã nguồn local** (nếu có): `<đường dẫn>` — <chứa gì, khi nào mở>

## 4. Giao thức Giải đáp (Bắt buộc cho Agent)

1. **Tra [`report.md`](./report.md)** cho câu hỏi về ý tưởng, kiến trúc, so sánh.
2. **Chưa đủ → mở tài liệu "Đọc tiếp"** (mục 2 ở trên), đúng phần liên quan, trả lời kèm URL / `path:line`.
3. **Vẫn chưa đủ → [`resource.md`](./resource.md) và mã nguồn local**, mở đọc trực tiếp, trích dẫn chính xác.
4. **Không có → tìm mới**: Docs chính thống → README & Source GitHub → Blog kỹ thuật uy tín. Gắn `✅` / `🔎` / `⚠️`, không đoán mò.
5. **Sau khi trả lời**: ý mới thuộc mindset → đề xuất bổ sung `report.md`; ý chi tiết → đề xuất thêm con trỏ vào bảng mục 3 hoặc `resource.md`. Hỏi người học trước khi sửa.

## 5. Quick Reference

- <3–6 gạch đầu dòng mindset cô đọng nhất từ `report.md` kèm nguồn ✅>
- **Bẫy hay gặp**: <1–2 dòng>

## 6. Câu hỏi mở

- <Từ mục Câu hỏi mở của `report.md`>

## 7. Quy ước làm việc

- Viết **tiếng Việt**, giữ nguyên tên API, lệnh CLI, đường dẫn, thuật ngữ tiếng Anh.
- Đi thẳng vào cơ chế và code, không giảng lý thuyết dài dòng.
- Mọi khẳng định kỹ thuật mới phải kèm nguồn và nhãn `✅` / `🔎` / `⚠️`.
```
