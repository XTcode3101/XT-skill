---
name: xt-report
description: 'Dùng khi người dùng gọi "xt-report", đưa resource.md, danh sách link, docs hoặc repo GitHub và muốn có báo cáo học tập tổng quan, nói "tổng hợp kiến thức", "viết report", "cho mình cái nhìn tổng quan", "nắm mindset", hoặc cần file report.md.'
---

# XT Report — Báo cáo Tổng quan để Nắm Mindset (`report.md`)

Đọc các nguồn trong `resource.md` (hoặc link/repo người dùng đưa), rồi viết `report.md`: một bản **tổng quan ngắn, dễ hiểu nhưng đủ ý** để người học nắm *cách nghĩ* về chủ đề trong 10–15 phút, kèm **2–3 tài liệu uy tín** để đọc chi tiết sau đó.

`report.md` là tấm bản đồ, không phải cuốn sách. Chi tiết API, code đầy đủ, edge case hiếm thuộc về các tài liệu được đề xuất ở mục "Đọc tiếp".

## Nguyên tắc viết

1. **Đọc thật trước khi viết**: mở đọc trực tiếp các nguồn chính trong `resource.md` (Tier 1/2), xác nhận cơ chế từ docs hoặc code. Báo cáo ngắn nhưng mọi ý vẫn phải đúng với nguồn.
2. **Tổng quan → chi tiết**: *Dùng để làm gì → Mindset cốt lõi → Gồm những gì → Chạy thế nào → Quyết định & bẫy chính → So sánh → Đọc tiếp*. Người đọc dừng ở mục nào cũng hiểu trọn phần đã đọc; không dùng khái niệm trước khi giới thiệu nó.
3. **Ngắn mà đủ**:
   - Tổng độ dài khoảng **800–1500 từ** (không tính sơ đồ và bảng), đọc trong 10–15 phút.
   - Mỗi thuật ngữ mới: 1 câu lời thường + 1 ví dụ hoặc so sánh đời thường.
   - Ưu tiên bảng và 1 sơ đồ Mermaid cho phần "gồm những gì / khác nhau thế nào".
   - Code: tối đa **1 đoạn ≤ 15 dòng**, và chỉ khi đó là "hợp đồng" cốt lõi (interface, chữ ký hàm chính). Còn lại trỏ tới tài liệu ở mục "Đọc tiếp".
4. **Nguồn gọn tại chỗ**: mỗi ý kỹ thuật kèm 1 nguồn ngắn ngay cạnh: `[Tên](URL)` hoặc `path/file.ts:line`, có nhãn `✅` (đã đọc) / `🔎` (mới thấy qua tìm kiếm) / `⚠️` (lưu ý phiên bản). Không chắc thì ghi vào mục **Câu hỏi mở**, không viết như sự thật.

## Quy trình

### Bước 1: Xác định đầu vào và trọng tâm

- **Có `resource.md`**: đọc nó, chọn các nguồn Tier 1/2 trả lời được 4 câu: dùng để làm gì, gồm thành phần nào, chạy thế nào, khác gì các lựa chọn liền kề.
- **Chỉ có link GitHub / repo local**: đọc `README.md`, file cấu hình gốc (`package.json`, `pyproject.toml`…), quét `docs/`, `src/`, `examples/` để định vị 3–5 file cốt lõi.
- **Xong khi**: có danh sách nguồn cần đọc và câu hỏi trọng tâm của người dùng.

### Bước 2: Đọc và rút mindset

- Đọc các nguồn đã chọn (có thể giao `code-explorer`, `docs-researcher` nếu nguồn lớn).
- Rút ra: bài toán gốc, 3–5 nguyên lý thiết kế (mindset), các thành phần chính, 1 luồng chạy điển hình, 3–5 quyết định/bẫy quan trọng nhất.
- **Xong khi**: mỗi ý định viết đều gắn được với một nguồn đã đọc.

### Bước 3: Chọn 2–3 tài liệu "Đọc tiếp"

Chọn **2–3 tài liệu** (không hơn) để người học đọc chi tiết, theo thứ tự ưu tiên:

1. Docs chính thống / spec / design doc chính chủ (Tier 1).
2. Mã nguồn hoặc README chuẩn của repo chính thức (Tier 2), chỉ rõ file/thư mục.
3. Tutorial chính chủ hoặc bài phân tích của đội kỹ thuật / chuyên gia uy tín (Tier 3–4).

Mỗi tài liệu phủ một vai trò khác nhau (ví dụ: 1 cái cho khái niệm & kiến trúc, 1 cái cho API/code, 1 cái cho thực hành hoặc vận hành), và cả bộ đọc được theo thứ tự sau khi xong `report.md`.

- **Xong khi**: mỗi tài liệu có lý do chọn, phần cụ thể cần đọc, và câu hỏi người học sẽ trả lời được sau khi đọc.

### Bước 4: Viết `report.md`

Ghi vào thư mục người dùng yêu cầu (mặc định cùng thư mục với `resource.md`), viết **tiếng Việt**, giữ nguyên tên API, lệnh, đường dẫn và thuật ngữ gốc tiếng Anh.

- **Xong khi**: file đã lưu, đúng khung dưới, trong ngân sách độ dài, mọi ý kỹ thuật có nguồn.

## Khung `report.md`

```markdown
# Tổng quan: <Tên chủ đề>

> Đọc trong ~10–15 phút để nắm mindset. Chi tiết: xem mục 7 "Đọc tiếp". Nguồn đầy đủ: [resource.md](resource.md).

## 1. Dùng để làm gì?

- **Bài toán**: <1–2 câu lời thường: ai gặp vấn đề gì>
- **Ví dụ**: <1 tình huống cụ thể, 2–3 câu>
- **Không phải là / Ngoài phạm vi**: <ranh giới, nhầm lẫn hay gặp>

## 2. Mindset cốt lõi

<3–5 nguyên lý, mỗi cái 1–2 câu: "nghĩ về nó thế này" + vì sao, kèm nguồn ✅>

## 3. Gồm những gì?

<Bảng: Thành phần | Là gì (lời thường) | Vai trò>
<1 sơ đồ Mermaid flowchart nối các thành phần>

## 4. Chạy thế nào?

<Một luồng điển hình 4–7 bước đánh số, dùng lại ví dụ ở mục 1. Tuỳ chọn 1 sequenceDiagram nếu luồng có nhiều bên.>
<Tuỳ chọn: 1 đoạn code ≤ 15 dòng cho hợp đồng cốt lõi, kèm `path:line`.>

## 5. Quyết định thiết kế & bẫy quan trọng

<3–5 gạch đầu dòng: lựa chọn A hay B và hệ quả, hoặc bẫy hay gặp + cách tránh, kèm nguồn ✅>

## 6. So sánh nhanh

<Bảng ngắn: tiêu chí | chủ đề này | 1–3 lựa chọn liền kề / phiên bản cũ. 1 câu "khi nào chọn cái nào". Không có nguồn thì ghi "chưa kiểm chứng".>

## 7. Đọc tiếp (2–3 tài liệu uy tín)

1. **[<Tên tài liệu>](<URL hoặc path>)** — <Docs chính thống / Repo / Bài phân tích>, <tác giả/tổ chức, phiên bản/năm> ✅
   - **Vì sao đọc**: <1 câu: nó dạy điều gì mà report chỉ lướt>
   - **Đọc phần nào**: <mục / file cụ thể>
   - **Đọc xong trả lời được**: <1–2 câu hỏi>
2. ...
3. ...

## 8. Câu hỏi mở

- <Điểm chưa kiểm chứng hoặc cần chạy thử mới kết luận được; bỏ mục này nếu không có>
```

## Lỗi hay gặp

| Lỗi | Sửa |
|---|---|
| Report dài như tài liệu tham khảo, chép nhiều code | Giữ 1 đoạn code hợp đồng ≤ 15 dòng; chi tiết chuyển sang mục "Đọc tiếp" |
| Tóm tắt rời rạc từng link | Gộp theo trục kiến thức của khung |
| Mục "Đọc tiếp" liệt kê 5–10 link | Chọn đúng 2–3, mỗi cái một vai trò, có "đọc phần nào" |
| Đề xuất blog SEO, video, bài không rõ tác giả | Chỉ chọn docs chính thống, repo chính thức, đội kỹ thuật / chuyên gia uy tín |
| Mindset viết thành định nghĩa sách giáo khoa | Viết dạng "nghĩ về nó thế này vì…", gắn với bài toán ở mục 1 |
