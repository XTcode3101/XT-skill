---
name: xt-explain-architecture
description: 'Dùng khi người dùng gọi "xt-explain-architecture", vừa code xong và muốn hiểu agent đã làm gì, cần tài liệu kiến trúc chi tiết từ code thật, hỏi "hệ thống này chạy thế nào", "mỗi file làm gì", "agent đã code những gì", hoặc cần file explain-architecture.md.'
---

# XT Explain Architecture — Agent đã làm gì

Sau khi agent code xong, `explain-architecture.md` cho người dùng biết **hệ thống thật sự đang chạy thế nào**, lấy từ code chứ không lấy từ plan. Người dùng sẽ **đọc kỹ**, nên bản này phải **thật chi tiết**: mỗi ý quan trọng có `file:line` làm chứng, để họ mở code ra kiểm tra được.

Người đọc đã biết mình yêu cầu gì. Giá trị của bản này nằm ở **những điều agent tự quyết khi code**: cách chia module, cách các tình huống sử dụng chạy qua code, các quy tắc xử lý lỗi/xung đột, chỗ code khác hoặc làm thêm so với yêu cầu.

## Quy trình

### Bước 1: Xác định phạm vi
- Phạm vi = thư mục hoặc dự án người dùng chỉ. Không chỉ thì lấy dự án hiện tại; dự án có nhiều phần lớn (vd backend + frontend + nhiều service) mà không rõ phần nào thì hỏi.
- Tìm nguồn so sánh: `docs/explain-plan.md`, spec, plan liên quan (`docs/superpowers/specs|plans/`). Có thì dùng để viết mục 0 và mục 5; nhiều spec qua nhiều đợt thì gộp các spec còn hiệu lực, bỏ spec đã bị thay. Không có thì mục 0 suy từ README/hội thoại và ghi rõ là suy ra.
- Không đọc file bí mật (`.env`, khóa, token); chỉ ghi là có tồn tại.

### Bước 2: Lập bản đồ module
Tự làm, nhanh: xem cây thư mục, điểm vào (main, server, router, CLI), file cấu hình build, README. Chia code thành các **module theo trách nhiệm** (không nhất thiết theo thư mục); file nằm giữa hai module thì xếp vào module gọi nó nhiều nhất. Xem kích thước bằng lệnh: số file code và số dòng của từng module — không tính test, file sinh tự động, `node_modules`, `dist`, `build`, `.venv`; prompt/markdown/skill là tài nguyên, không phải code. Ghi chú luôn module nào gọi module nào, để Bước 3 biết code có tách độc lập được không.

Liệt kê luôn **danh sách luồng nghiệp vụ dự kiến** từ route, màn hình, lệnh CLI, spec. Người dùng cuối luôn là đối tượng đầu tiên của luồng, kể cả khi họ đi qua hệ thống trung gian; thao tác của admin cũng là luồng người dùng (người dùng là admin).

### Bước 3: Đọc sâu bằng subagent đọc code
**Mặc định giao cho một subagent `code-explorer` đọc toàn bộ code** (không có thì `Explore` hoặc `general-purpose`), lời dặn lấy từ `module-reader-prompt.md` với "lô" là toàn bộ các module. Agent chính không đọc dàn trải để giữ đầu óc cho việc kiểm tra và viết; trong lúc chờ, agent chính tự đọc phần "keo" (điểm vào, router, cấu hình, chỗ khởi tạo và nối các module) — xương sống để ghép các luồng nghiệp vụ.

**Chỉ chia thành nhiều subagent song song khi thật sự hiệu quả hơn.** Chia quá vụn thì chậm hơn (tốn công giao việc, gộp, kiểm tra lại) và mất khả năng nối luồng giữa các module.

Chia khi **cả hai** điều sau đúng (dựa vào bản đồ module và kích thước ở Bước 2):
1. Một subagent đọc hết sẽ quá dài hoặc quá nặng để giữ trọn trong đầu.
2. Code tách được thành vài phần **hiểu được độc lập** — mỗi phần lo một việc riêng, đủ lớn để đáng một agent, và chỉ gọi sang phần khác qua vài điểm nối rõ ràng (vd backend/frontend, các service riêng, các package riêng).

Không chia khi: các module gọi chéo nhau dày đặc, luồng nào cũng chạy xuyên qua gần hết code, hoặc mỗi phần quá nhỏ — lúc đó agent nào cũng phải đọc lan sang phần khác, chia chỉ thêm việc.

**Cách chia lô (khi đã quyết chia):**
- Mỗi lô là **trọn một hoặc vài module liền nhau** — module hay gọi nhau thì cho chung lô. Module quá lớn thì cắt theo thư mục con. Ít lô mà mỗi lô đủ lớn tốt hơn nhiều lô vụn.
- Phần "keo" vẫn do agent chính tự đọc, không giao cho lô nào.
- Giao tất cả các lô trong **một lượt** để chạy cùng lúc. Lời dặn lấy từ `module-reader-prompt.md`: điền các module và file của lô, mô tả 1 dòng các module khác, danh sách luồng dự kiến ở Bước 2.

Subagent trả về **dữ kiện gọn theo mẫu** (không viết văn), để agent chính gộp nhanh. Không gọi được subagent → agent chính tự đọc theo đúng các phần trong `module-reader-prompt.md`.

**Sau khi subagent trả về:**
  - Với kết quả của **từng** agent, mở code kiểm 3 `file:line` bất kỳ. Sai từ 1 cái trở lên → tự đọc lại phần code agent đó phụ trách.
  - Ý nào thiếu `file:line` → tự kiểm tra trong code, không kiểm được thì bỏ.
  - Mở code kiểm tra lại mọi ý sẽ đưa vào mục 4 (logic) và các điểm bất thường.
  - Luồng nghiệp vụ đi qua nhiều module hoặc nhiều lô → ghép các mảnh của từng lô vào xương sống "keo" đã tự đọc; chỗ nào còn hở thì đọc thêm code ở đó.

### Bước 4: Viết `docs/explain-architecture.md`
Không có `docs/` thì tạo. Đã có file: phạm vi trùng thì cập nhật (giữ phần còn đúng, sửa phần code đã đổi); phạm vi khác thì tạo `explain-architecture-<phạm-vi>.md`.

File gồm đúng các phần sau, theo thứ tự:

**Đầu file** — phạm vi đã đọc; ngày viết; link tương đối tới spec/plan/explain-plan nếu có; câu "mọi `file:line` lấy từ code tại thời điểm viết"; mục lục.

**0. Bạn đã yêu cầu gì** — 3–7 gạch đầu dòng, mỗi dòng một yêu cầu chính.

**1. Hệ thống làm gì** — một đoạn lời thường: ai dùng, dùng để làm gì, nằm ở đâu trong hệ thống lớn hơn (gọi ai, ai gọi nó). Kèm một sơ đồ mermaid `flowchart` tổng thể: người dùng, hệ thống, các dịch vụ bên ngoài.

**2. Các module chính** — một sơ đồ mermaid các module và chiều phụ thuộc. Sau đó mỗi module một mục `### 2.x <Tên theo việc làm>`, gồm:
- Lo việc gì (2–4 câu).
- Các file thuộc module.
- Điểm vào chính (`file:line`) — chỗ bên ngoài gọi vào module.
- Phụ thuộc vào module nào, module nào phụ thuộc vào nó.
- Vì sao tách riêng (nếu đọc code thấy lý do).

**3. Các luồng nghiệp vụ chính** — mỗi tình huống sử dụng một mục `### 3.x`, đặt tên theo việc người dùng làm ("Gửi câu hỏi pháp lý", "Mất mạng giữa chừng"), không theo endpoint hay hàm. Mỗi luồng gồm:
- Một sơ đồ mermaid `sequenceDiagram`, người dùng là đối tượng đầu tiên, các bước đi qua module.
- Danh sách bước đánh số. Mỗi bước: việc xảy ra bằng lời thường → hàm/file thực hiện (`file:line`).
- Các nhánh: lỗi, hủy giữa chừng, đầu vào sai, trường hợp đặc biệt — mỗi nhánh nói điều kiện và người dùng thấy gì.

Luồng khởi động, triển khai, chuyển dữ liệu thì gom vào một mục "Luồng vận hành" ở cuối phần 3.

**4. Các logic chính** — mỗi quy tắc một mục `### 4.x`, đặt tên theo vấn đề ("Hai request ghi cùng lúc", "Model trả lỗi giữa chừng", "Vượt giới hạn 50 bản ghi"), không theo file. Mỗi mục:
- **Tình huống** — khi nào xảy ra.
- **Xử lý** — quy tắc cụ thể: điều kiện, thứ tự ưu tiên, con số (giới hạn, timeout, số lần thử lại), kèm `file:line`.
- **Vì sao** — lý do (từ comment, spec, hoặc suy luận — ghi rõ nếu là suy luận).
- **Mặt bất lợi** — nếu có.

Gom đủ các nhóm có trong code: xung đột và đồng thời, lỗi và thử lại, giới hạn và kiểm tra đầu vào, bảo mật và phân quyền, cache và trạng thái, dọn dẹp tài nguyên.

**5. Chỗ code khác hoặc làm thêm so với yêu cầu** — có spec/plan thì đối chiếu: mỗi điểm một dòng, nói khác gì và `file:line`. Thêm các điểm bất thường thấy khi đọc: code không dùng, comment lệch với code, giá trị viết cứng, chỗ có vẻ là bug, dữ liệu nhạy cảm bị lộ. Ghi rõ là quan sát khi đọc, chưa chạy thử (không chạy test hay chạy app trừ khi người dùng yêu cầu).

**6. Mỗi file làm gì** — xếp theo module (cùng thứ tự mục 2). Mỗi module một bảng:

| File | Làm gì | Hàm/lớp quan trọng |
|---|---|---|

- *Làm gì*: 1–2 câu.
- *Hàm/lớp quan trọng*: 1–5 cái, mỗi cái `tên` (`file:line`) — việc nó làm.
- Test, file cấu hình, tài nguyên tĩnh: gom mỗi loại thành một dòng (vd "`test/` — 26 file, ~190 test, chạy bằng `npm test`").

### Bước 5: Tự kiểm tra
- Lấy ngẫu nhiên 5 `file:line` trong bài, mở code xác nhận đúng chỗ.
- Mọi module ở mục 2 đều có mặt ở mục 6; mọi file code đều nằm trong một bảng ở mục 6.
- Mục 3 kể theo tình huống người dùng, không có mục nào tên là endpoint hay tên hàm.
- Mục 4 xếp theo vấn đề, không có mục nào tên là tên file.
- Từ chuyên môn nào xuất hiện lần đầu mà chưa giải thích → giải thích ngay tại đó.

### Bước 6: Trả lời người dùng
Ngắn: link file, số module và số luồng, 2–3 quyết định của agent đáng đọc kỹ nhất, các điểm bất thường quan trọng nhất ở mục 5.

## Độ dài
Không giới hạn — viết đủ chi tiết để người đọc hiểu hệ thống mà không cần hỏi lại. Chi tiết nghĩa là nhiều sự thật kiểm chứng được (bước, điều kiện, con số, `file:line`), không phải nhiều lời.

## Cách viết
- Tiếng Việt (trừ khi người dùng yêu cầu khác), gọi người đọc là "bạn", câu ngắn.
- Mỗi đoạn: việc xảy ra trước bằng lời thường, tên kỹ thuật và `file:line` sau.
- Cụ thể: "thử lại 3 lần, mỗi lần chờ gấp đôi, bắt đầu 500ms (`retry.ts:12`)", không phải "có cơ chế thử lại".

**Ví dụ một bước trong luồng:**

> 3. Hệ thống kiểm tra bạn có quyền dùng agent này không. Không có thì trả lỗi 403 ngay, chưa gọi model. — `checkAgentAccess` (`src/auth.ts:41`)
