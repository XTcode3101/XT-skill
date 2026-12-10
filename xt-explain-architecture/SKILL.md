---
name: xt-explain-architecture
description: 'Dùng khi người dùng gọi "xt-explain-architecture", vừa code xong và muốn hiểu agent đã làm gì, cần tài liệu kiến trúc chi tiết từ code thật, hỏi "hệ thống này chạy thế nào", "mỗi file làm gì", "agent đã code những gì", hoặc cần file explain-architecture.md.'
---

# XT Explain Architecture — Agent đã làm gì

Sau khi agent code xong, `explain-architecture.md` cho người dùng biết **hệ thống thật sự đang chạy thế nào**, lấy từ code chứ không lấy từ plan. Người dùng sẽ **đọc kỹ**, nên bản này phải **thật chi tiết**: mỗi ý quan trọng có `file:line` làm chứng để họ mở code ra kiểm tra được.

Người đọc đã biết mình yêu cầu gì. Giá trị của bản này nằm ở **những điều agent tự quyết khi code**: cách chia module, cách các tình huống sử dụng chạy qua code, các quy tắc xử lý lỗi và xung đột, chỗ code khác hoặc làm thêm so với yêu cầu.

## Chia vai

| Ai | Làm gì |
|---|---|
| **Subagent đọc code** (`code-explorer`; không có thì `Explore` hoặc `general-purpose`) | Đọc toàn bộ code, kể cả phần "keo" nối các module (điểm vào, router, cấu hình, khởi tạo); trả về dữ kiện gọn kèm `file:line` theo mẫu `module-reader-prompt.md`. |
| **Agent chính** | **Chỉ điều phối:** lập bản đồ sơ bộ, giao việc, kiểm tra chéo kết quả, hỏi lại subagent chỗ còn hở, rồi viết tài liệu từ dữ kiện nhận được. |

Agent chính không tự đọc code dàn trải; chỉ mở code để kiểm tra chéo vài `file:line`. Không gọi được subagent thì agent chính tự đọc, theo đúng các phần trong `module-reader-prompt.md`.

## Quy trình

### Bước 1: Xác định phạm vi và nguồn so sánh
- Phạm vi là thư mục hoặc dự án người dùng chỉ. Không chỉ thì lấy dự án hiện tại. Dự án có nhiều phần lớn (backend, frontend, nhiều service) mà không rõ phần nào thì hỏi.
- Tìm nguồn so sánh: `docs/explain-plan.md`, spec, plan (`docs/superpowers/specs|plans/`). Nhiều spec qua nhiều đợt thì lấy các spec còn hiệu lực, bỏ spec đã bị thay. Không có nguồn nào thì mục 0 suy từ README hoặc hội thoại, ghi rõ là suy ra.
- Không đọc file bí mật (`.env`, khóa, token); chỉ ghi là có tồn tại.

### Bước 2: Lập bản đồ sơ bộ (agent chính, làm nhanh — chỉ đủ để giao việc)
- Xem cây thư mục, tên các điểm vào (main, server, router, CLI), file cấu hình build, README. Không đọc sâu nội dung code.
- Chia code thành **module theo trách nhiệm**, không nhất thiết theo thư mục. File nằm giữa hai module thì xếp vào module gọi nó nhiều nhất.
- Ghi lại: file của từng module, kích thước (đếm bằng lệnh, không tính test, file sinh tự động, thư viện, build), và module nào gọi module nào.
- Liệt kê **các luồng nghiệp vụ dự kiến** từ route, màn hình, lệnh CLI, spec. Người dùng cuối luôn là đối tượng đầu tiên của luồng, kể cả khi họ đi qua hệ thống trung gian. Thao tác của admin cũng là luồng người dùng.

### Bước 3: Đọc sâu
**Mặc định: một subagent đọc toàn bộ code.** Điền `module-reader-prompt.md` với toàn bộ module, danh sách luồng dự kiến, rồi giao đi.

**Chỉ chia nhiều subagent song song khi thật sự hiệu quả hơn**, tức là cả hai điều sau đều đúng:
1. Một subagent đọc hết sẽ quá dài hoặc quá nặng để giữ trọn trong đầu.
2. Code tách được thành vài phần **hiểu được độc lập**: mỗi phần lo một việc riêng, đủ lớn để đáng một agent, chỉ gọi sang phần khác qua vài điểm nối rõ ràng (backend và frontend, các service riêng, các package riêng).

Không chia khi các module gọi chéo nhau dày đặc, khi luồng nào cũng chạy xuyên qua gần hết code, hoặc khi mỗi phần quá nhỏ. Lúc đó agent nào cũng phải đọc lan sang phần khác; chia chỉ thêm công giao việc, gộp và kiểm tra.

Khi chia: mỗi phần là trọn một hoặc vài module hay gọi nhau; module quá lớn thì cắt theo thư mục con; ít phần mà mỗi phần đủ lớn tốt hơn nhiều phần vụn. **Phần "keo" giao cho một subagent riêng** (hoặc gộp vào phần chứa điểm vào chính), kèm nhiệm vụ kể các luồng nghiệp vụ xuyên module ở mức "đi qua module nào, theo thứ tự nào". Giao tất cả trong **một lượt** để chạy cùng lúc.

### Bước 4: Kiểm tra chéo và hỏi lại (agent chính)
- Với kết quả của **từng** subagent, mở code kiểm 3 `file:line` bất kỳ. Sai từ 1 cái trở lên thì giao lại phần đó (cho chính subagent ấy kèm chỗ sai, hoặc subagent mới).
- Ý nào thiếu `file:line`, hoặc ý sẽ đưa vào mục 4 (logic) và mục 5 (điểm bất thường) mà nghe chưa chắc: gửi lại subagent để xác minh, không kiểm được thì bỏ.
- Ghép các mảnh luồng theo khung xuyên module. Chỗ nào còn hở (bước nối giữa hai module chưa ai kể) thì hỏi lại subagent phụ trách, gom các câu hỏi vào một lượt.

### Bước 5: Viết `docs/explain-architecture.md`
Không có `docs/` thì tạo. Đã có file: cùng phạm vi thì cập nhật (giữ phần còn đúng, sửa phần code đã đổi); khác phạm vi thì tạo `explain-architecture-<phạm-vi>.md`.

File gồm đúng các phần sau, theo thứ tự:

**Đầu file** — phạm vi đã đọc; ngày viết; link tương đối tới spec, plan, explain-plan nếu có; câu "mọi `file:line` lấy từ code tại thời điểm viết"; mục lục.

**0. Bạn đã yêu cầu gì** — 3–7 gạch đầu dòng, mỗi dòng một yêu cầu chính.

**1. Hệ thống làm gì** — một đoạn lời thường: ai dùng, dùng để làm gì, nằm ở đâu trong hệ thống lớn hơn (gọi ai, ai gọi nó). Kèm sơ đồ mermaid `flowchart` tổng thể: người dùng, hệ thống, các dịch vụ bên ngoài.

**2. Các module chính** — sơ đồ mermaid các module và chiều phụ thuộc. Sau đó mỗi module một mục `### 2.x <Tên theo việc làm>`:
- Lo việc gì (2–4 câu).
- Các file thuộc module.
- Điểm vào chính (`file:line`) — chỗ bên ngoài gọi vào.
- Phụ thuộc vào module nào, module nào phụ thuộc vào nó.
- Vì sao tách riêng (nếu đọc code thấy lý do).

**3. Các luồng nghiệp vụ chính** — mỗi tình huống sử dụng một mục `### 3.x`, đặt tên theo việc người dùng làm ("Gửi câu hỏi", "Mất mạng giữa chừng"), không theo endpoint hay hàm. Mỗi luồng:
- Sơ đồ mermaid `sequenceDiagram`, người dùng là đối tượng đầu tiên, các bước đi qua module.
- Các bước đánh số. Mỗi bước: việc xảy ra bằng lời thường → hàm thực hiện (`file:line`).
- Các nhánh: lỗi, hủy giữa chừng, đầu vào sai, trường hợp đặc biệt — mỗi nhánh nói điều kiện và người dùng thấy gì.

Luồng khởi động, triển khai, chuyển dữ liệu gom vào mục "Luồng vận hành" ở cuối phần 3.

**4. Các logic chính** — mỗi quy tắc một mục `### 4.x`, đặt tên theo vấn đề ("Hai request ghi cùng lúc", "Model trả lỗi giữa chừng"), không theo file. Mỗi mục:
- **Tình huống** — khi nào xảy ra.
- **Xử lý** — quy tắc cụ thể: điều kiện, thứ tự ưu tiên, con số (giới hạn, timeout, số lần thử lại), kèm `file:line`.
- **Vì sao** — lý do lấy từ comment, spec, hoặc suy luận (ghi rõ nếu là suy luận).
- **Mặt bất lợi** — nếu có.

Phủ đủ các nhóm có trong code: xung đột và đồng thời, lỗi và thử lại, giới hạn và kiểm tra đầu vào, bảo mật và phân quyền, cache và trạng thái, dọn dẹp tài nguyên.

**5. Chỗ code khác hoặc làm thêm so với yêu cầu** — có spec hoặc plan thì đối chiếu, mỗi điểm một dòng: khác gì, `file:line`. Thêm điểm bất thường thấy khi đọc: code không dùng, comment lệch code, giá trị viết cứng, chỗ có vẻ là bug, dữ liệu nhạy cảm bị lộ. Ghi rõ là quan sát khi đọc, chưa chạy thử (không chạy test hay app trừ khi người dùng yêu cầu).

**6. Mỗi file làm gì** — xếp theo module, cùng thứ tự mục 2. Mỗi module một bảng:

| File | Làm gì | Hàm/lớp quan trọng |
|---|---|---|

- *Làm gì*: 1–2 câu.
- *Hàm/lớp quan trọng*: 1–5 cái, mỗi cái `tên` (`file:line`) — việc nó làm.
- Test, cấu hình, tài nguyên tĩnh: gom mỗi loại thành một dòng (vd "`test/` — 26 file, chạy bằng `npm test`").

### Bước 6: Tự kiểm tra
- Lấy ngẫu nhiên 5 `file:line` trong bài, mở code xác nhận đúng chỗ.
- Mọi module ở mục 2 có mặt ở mục 6; mọi file code nằm trong một bảng ở mục 6.
- Mục 3 không có mục nào tên là endpoint hay tên hàm; mục 4 không có mục nào tên là tên file.
- Từ chuyên môn nào xuất hiện lần đầu mà chưa giải thích thì giải thích ngay tại đó.

### Bước 7: Trả lời người dùng
Ngắn: link file, số module và số luồng, 2–3 quyết định của agent đáng đọc kỹ nhất, các điểm bất thường quan trọng nhất ở mục 5.

## Độ dài
Không giới hạn. Viết đủ để người đọc hiểu hệ thống mà không cần hỏi lại. Chi tiết nghĩa là nhiều sự thật kiểm chứng được (bước, điều kiện, con số, `file:line`), không phải nhiều lời.

## Cách viết
- Tiếng Việt (trừ khi người dùng yêu cầu khác), gọi người đọc là "bạn", câu ngắn.
- Việc xảy ra trước bằng lời thường, tên kỹ thuật và `file:line` sau.
- Cụ thể: "thử lại 3 lần, mỗi lần chờ gấp đôi, bắt đầu 500ms (`retry.ts:12`)", không phải "có cơ chế thử lại".

**Ví dụ một bước trong luồng:**

> 3. Hệ thống kiểm tra bạn có quyền dùng agent này không. Không có thì trả lỗi 403 ngay, chưa gọi model. — `checkAgentAccess` (`src/auth.ts:41`)
