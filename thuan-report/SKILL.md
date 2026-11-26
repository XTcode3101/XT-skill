---
name: thuan-report
description: Đọc sâu các tài liệu từ resource.md, danh sách link hoặc repo GitHub để tổng hợp thành báo cáo học tập kỹ thuật chi tiết, cô đọng, không lan man và lưu vào report.md. Dùng khi người dùng gọi "thuan-report", đưa file resource.md hoặc link GitHub/docs và yêu cầu viết báo cáo học tập, tổng hợp kiến thức chi tiết, hoặc tạo file report.md.
---

# Thuan Report — Tổng hợp Báo cáo Học tập Kỹ thuật (`report.md`)

Đọc trực tiếp các nguồn tài liệu trong `resource.md` (hoặc link/repo người dùng cung cấp) và tổng hợp thành một bản báo cáo kỹ thuật chuyên sâu, súc tích trong `report.md`.

## Nguyên tắc viết báo cáo (Core Rules)

1. **Đọc thật trước khi viết (`✅`)**:
   - Mở đọc trực tiếp nội dung từng tài liệu và file mã nguồn trong `resource.md` (biến các nguồn `🔎` thành `✅`).
   - Nếu gặp repo GitHub lớn hoặc nhiều tài liệu, có thể huy động subagent `code-explorer`, `docs-researcher`, và dùng `fact-checker` để kiểm chứng chéo các nhận định quan trọng trước khi viết.
2. **Viết từ TỔNG QUAN đến CHI TIẾT (bắt buộc)**:
   - Thứ tự cố định: *Hệ thống dùng để làm gì → Kiến trúc gồm những thành phần chính nào → Chi tiết từng thành phần → Vận hành → So sánh với kiến trúc cũ / hiện tại / tương lai*.
   - Người đọc dừng ở bất kỳ mục nào cũng phải hiểu được trọn vẹn phần đã đọc. Không dùng một khái niệm trước khi nó được giới thiệu; không nhảy vào code/API trước khi người đọc biết thành phần đó nằm ở đâu trong bức tranh chung.
   - Gộp thông tin từ nhiều nguồn theo trục kiến thức, không tóm tắt rời rạc từng link.
3. **Dễ hiểu nhưng vẫn kỹ thuật, không lan man**:
   - Bỏ lời mở đầu sáo rỗng ("Trong kỷ nguyên AI hiện nay...").
   - Mỗi thuật ngữ mới: giải thích 1 câu bằng lời thường ngay lần đầu xuất hiện, kèm 1 ví dụ cụ thể hoặc phép so sánh đời thường. Ưu tiên bảng và sơ đồ cho phần "gồm những gì / khác nhau thế nào".
   - Mỗi phần lớn mở đầu bằng 1–2 câu "phần này trả lời câu hỏi gì". Mỗi câu còn lại mang thông tin cụ thể (cơ chế, hàm, tham số, ràng buộc, lý do thiết kế).
   - Mục so sánh (cũ / hiện tại / tương lai) phải dựa trên nguồn: changelog/what's-new/migration guide cho "cũ → nay", docs so sánh hoặc đối tượng liền kề cho "hiện tại", roadmap/spec draft/issue cho "tương lai". Không có nguồn thì ghi rõ "chưa kiểm chứng", không suy đoán.
4. **Mọi khẳng định kỹ thuật đều có nguồn tại chỗ**:
   - Ghi kèm nhãn `✅`/`🔎`/`⚠️` và trích dẫn rõ nguồn ngay cạnh nhận định: `[Tên docs](URL)` hoặc `path/to/file.ts:line` (tên hàm/class).
   - Không chắc chắn hoặc tài liệu chưa nói rõ thì ghi thẳng vào mục **Chưa kiểm chứng / Câu hỏi mở**, tuyệt đối không suy đoán như sự thật.

## Quy trình thực hiện (Steps)

### Bước 1: Nhận diện đầu vào (`resource.md` hoặc trực tiếp GitHub Repo) & Xác định trọng tâm

Xử lý linh hoạt theo loại đầu vào người dùng cung cấp:

- **Trường hợp A — Đầu vào là `resource.md` (hoặc danh sách nhiều link)**:
  - Đọc `resource.md` và đối chiếu với câu hỏi/yêu cầu cụ thể của người dùng để chọn ra các nguồn và file code cần khai thác sâu.
- **Trường hợp B — Đầu vào là 1 link GitHub hoặc đường dẫn repo cục bộ (không có `resource.md`)**:
  - Tự thực hiện bước lọc nhanh trong repo trước khi viết:
    1. Đọc `README.md` và file cấu hình gốc (`package.json`, `pyproject.toml`, `Cargo.toml`...) để nắm kiến trúc tổng thể và entry point.
    2. Quét cây thư mục (`docs/`, `src/`, `examples/`, `packages/`...) hoặc giao `code-explorer` định vị **3–7 file mã nguồn và docs cốt lõi** cài đặt tính năng người dùng yêu cầu (không dừng lại ở việc chỉ tóm tắt `README.md`).
- **Xong khi**: Có danh sách cụ thể các tài liệu và đường dẫn file mã nguồn cốt lõi cần mở đọc sâu để giải quyết yêu cầu của người dùng.

### Bước 2: Khai thác sâu tài liệu & Mã nguồn (Deep Extraction)

- Đọc nội dung các tài liệu Tier 1/2/3 và các file mã nguồn được trỏ tới.
- Khi đọc mã nguồn hoặc docs API, trích xuất chính xác:
  - Chữ ký hàm/interface, kiểu dữ liệu, cờ CLI.
  - Luồng điều khiển từ lúc gọi đến lúc kết thúc (state transitions, lifecycle).
  - Cách xử lý lỗi, hủy tác vụ (abort/cancel), dọn dẹp tài nguyên (cleanup), và giới hạn (concurrency/timeout).
- **Xong khi**: Toàn bộ các nguồn chính dùng trong báo cáo đã được đọc xác thực (`✅`) và có đủ dữ kiện code/cơ chế thực tế.

### Bước 3: Đối chiếu chéo & Kiểm chứng (Triangulation)

- Đối chiếu giữa Docs và Mã nguồn thực tế: Nếu docs viết một kiểu nhưng code cài đặt có điểm khác biệt hoặc có bug/giới hạn ngầm, ghi nhận rõ cả hai kèm `file:line`.
- **Xong khi**: Không còn mâu thuẫn nào giữa các nguồn bị bỏ sót và mọi khẳng định đều gắn được với nguồn gốc.

### Bước 4: Viết `report.md`

- Biên soạn `report.md` tại thư mục người dùng yêu cầu (hoặc cùng thư mục với `resource.md`) theo khung chuẩn bên dưới.
- Viết bằng **tiếng Việt**; giữ nguyên tên API, lệnh CLI, đường dẫn file, đoạn code và thuật ngữ kỹ thuật gốc bằng tiếng Anh.
- **Xong khi**: File `report.md` đã được lưu, mọi khẳng định đều có trích dẫn `✅`/`🔎`/`⚠️`, có sơ đồ luồng và code mẫu trích từ nguồn thật.

## Khung chuẩn của `report.md`

Tùy theo yêu cầu của người dùng mà điều chỉnh độ sâu từng phần, nhưng cấu trúc chuẩn gồm các mục sau (chỉ giữ mục có thông tin thực chất):

```markdown
# Báo cáo học tập: <Tên chủ đề>

## 1. Hệ thống này dùng để làm gì?

- **Bài toán**: <1–2 câu bằng lời thường: ai gặp vấn đề gì mà cần hệ thống này>
- **Ví dụ tình huống thực tế**: <1 kịch bản cụ thể, có nhân vật/bước đi>
- **Không dùng khi / Ngoài phạm vi**: <Ranh giới; nhầm lẫn thường gặp với công nghệ khác>
- **Tóm tắt 3–5 điểm mấu chốt**: <Gạch đầu dòng ngắn kèm nguồn ✅>

## 2. Kiến trúc tổng quan: gồm những thành phần chính nào?

- **Bảng thành phần**: <Tên | là gì (1 câu thường) | vai trò | nơi cài đặt `file:line`>
- **Sơ đồ tổng thể** (Mermaid `flowchart`): các thành phần nối với nhau thế nào.
- **Một luồng chạy hoàn chỉnh từ đầu đến cuối** (Mermaid `sequenceDiagram`) + giải thích từng bước bằng ví dụ ở mục 1.

## 3. Chi tiết từng thành phần

(Mỗi thành phần ở bảng mục 2 là một tiểu mục `### 3.x`, theo cùng mẫu:)

- **Là gì & làm gì**: <2–3 câu + ví dụ>
- **Hợp đồng / API cốt lõi**: <Chữ ký hàm, tham số, giá trị trả về kèm nguồn `file:line` ✅>
- **Mẫu code chuẩn** (trích hoặc rút gọn từ nguồn thật, ghi `path:line`).
- **Quy tắc bắt buộc & Bẫy hay gặp**: <Vòng đời, abort, lỗi, timeout, khác biệt docs vs code... kèm nguồn ✅>

## 4. Vận hành, Quan sát & Chạy thử

- **Lệnh chạy thử tối giản**: <Lệnh CLI cụ thể>
- **Cách quan sát & Debug**: <Log ở đâu, sự kiện nào báo hoàn tất, kiểm tra rò rỉ tài nguyên>

## 5. So sánh: kiến trúc cũ / hiện tại / tương lai

- **Cũ → nay**: <Cách làm trước đây hoặc phiên bản trước; điều gì đổi và vì sao (changelog, what's-new, migration guide ✅)>
- **Hiện tại (đặt cạnh các lựa chọn liền kề)**: <Bảng so sánh: tiêu chí | công nghệ này | lựa chọn khác; khi nào chọn cái nào ✅>
- **Tương lai**: <Roadmap/draft/issue đang mở; việc nào đã có nguồn, việc nào chưa kiểm chứng ✅/🔎>

## 7. Câu hỏi mở / Chưa kiểm chứng

- <Những điểm tài liệu chưa nói rõ hoặc cần viết test chạy thực tế mới kết luận được>

## 8. Nguồn đã dùng trong báo cáo

- ✅ [Tên nguồn 1](<URL hoặc path>) — <Thông tin đã lấy>
- ✅ [Tên nguồn 2](<URL hoặc path>) — <Thông tin đã lấy>
```
