---
name: xt-explain-architecture
description: 'Dùng khi người dùng gọi "xt-explain-architecture", vừa code xong và muốn hiểu agent đã làm gì, cần tài liệu kiến trúc từ code thật (bản tổng quan và bản chi tiết), hỏi "hệ thống này chạy thế nào", "mỗi file làm gì", "agent đã code những gì", hoặc cần file explain-architecture.'
---

# XT Explain Architecture — Agent đã làm gì

Sau khi agent code xong, skill này cho người dùng biết **hệ thống thật sự đang chạy thế nào**, lấy từ code chứ không lấy từ plan. Kết quả là **hai file**:

| File | Dành cho | Đặc điểm |
|---|---|---|
| `docs/explain-architecture-overview.md` | Đọc nhanh để nắm bức tranh | Dễ hiểu, lời thường, sơ đồ, không có `file:line`. Đọc 10–15 phút là hiểu hệ thống làm gì và chạy ra sao. |
| `docs/explain-architecture-detail.md` | Đọc kỹ để lấy tư duy | Thật chi tiết: tư duy thiết kế, từng bước, từng quy tắc, từng file, mỗi ý có `file:line` làm chứng. |

Người đọc đã biết mình yêu cầu gì. Giá trị của hai bản nằm ở **những điều agent tự quyết khi code**: tư duy đằng sau cách làm, cách chia module, cách các tình huống sử dụng chạy qua code, các quy tắc xử lý lỗi và xung đột, chỗ code khác hoặc làm thêm so với yêu cầu.

## Chia vai

| Ai | Làm gì |
|---|---|
| **Subagent đọc code** (`code-explorer`; không có thì `Explore` hoặc `general-purpose`) | Đọc toàn bộ code, kể cả phần "keo" nối các module (điểm vào, router, cấu hình, khởi tạo); trả về dữ kiện gọn kèm `file:line` theo mẫu `module-reader-prompt.md`. |
| **Agent chính** | **Chỉ điều phối:** lập bản đồ sơ bộ, giao việc, kiểm tra chéo kết quả, hỏi lại subagent chỗ còn hở, rồi viết tài liệu từ dữ kiện nhận được. |

Agent chính không tự đọc code dàn trải; chỉ mở code để kiểm tra chéo vài `file:line`. Không gọi được subagent thì agent chính tự đọc, theo đúng các phần trong `module-reader-prompt.md`.

## Quy trình

### Bước 1: Xác định phạm vi và nguồn so sánh
- Phạm vi là thư mục hoặc dự án người dùng chỉ. Không chỉ thì lấy dự án hiện tại. Dự án có nhiều phần lớn (backend, frontend, nhiều service) mà không rõ phần nào thì hỏi.
- Tìm nguồn so sánh: `docs/explain-plan.md`, spec, plan (`docs/superpowers/specs|plans/`). Nhiều spec qua nhiều đợt thì lấy các spec còn hiệu lực, bỏ spec đã bị thay. Không có nguồn nào thì mục "Bạn đã yêu cầu gì" suy từ README hoặc hội thoại, ghi rõ là suy ra.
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
- Ý nào thiếu `file:line`, hoặc ý sẽ đưa vào mục 5 (logic) và mục 6 (điểm bất thường) của bản chi tiết mà nghe chưa chắc: gửi lại subagent để xác minh, không kiểm được thì bỏ.
- Ghép các mảnh luồng theo khung xuyên module. Chỗ nào còn hở (bước nối giữa hai module chưa ai kể) thì hỏi lại subagent phụ trách, gom các câu hỏi vào một lượt.

### Bước 5: Viết bản chi tiết `docs/explain-architecture-detail.md`
Viết bản chi tiết trước; bản tổng quan rút từ đây ra. Không có `docs/` thì tạo. Đã có file: cùng phạm vi thì cập nhật (giữ phần còn đúng, sửa phần code đã đổi); khác phạm vi thì thêm hậu tố phạm vi vào tên cả hai file (`explain-architecture-<phạm-vi>-detail.md`).

File gồm đúng các phần sau, theo thứ tự:

**Đầu file** — link sang bản tổng quan; phạm vi đã đọc; ngày viết; link tương đối tới spec, plan, explain-plan nếu có; câu "mọi `file:line` lấy từ code tại thời điểm viết"; mục lục.

**0. Bạn đã yêu cầu gì** — 3–7 gạch đầu dòng, mỗi dòng một yêu cầu chính.

**1. Hệ thống làm gì** — một đoạn lời thường: ai dùng, dùng để làm gì, nằm ở đâu trong hệ thống lớn hơn (gọi ai, ai gọi nó). Kèm sơ đồ mermaid `flowchart` tổng thể: người dùng, hệ thống, các dịch vụ bên ngoài.

**2. Tư duy thiết kế** — 3–7 nguyên tắc cốt lõi giải thích **vì sao code có hình dạng như hiện nay**. Đây là phần giúp người đọc nghĩ được như người thiết kế. Mỗi nguyên tắc một mục:
- **Nguyên tắc** — một câu (vd "Server không giữ trạng thái: mọi thứ cần cho một lượt chat đều đi kèm request").
- **Vì sao** — vấn đề nó giải quyết, lấy từ spec, comment, hoặc suy luận (ghi rõ nếu là suy luận).
- **Thể hiện ở đâu trong code** — 2–4 chỗ cụ thể (`file:line`).
- **Cái giá phải trả** — điều trở nên khó hơn vì nguyên tắc này.
- **Hệ quả khi sửa code** — muốn thêm hoặc sửa tính năng thì phải tôn trọng điều gì.

Rút nguyên tắc từ những gì lặp lại khắp code (cách xử lý lỗi, chỗ đặt ranh giới tin cậy, cách giữ trạng thái, cách chia trách nhiệm), không bịa ra nguyên tắc chỉ thấy ở một chỗ.

**3. Các module chính** — sơ đồ mermaid các module và chiều phụ thuộc. Sau đó mỗi module một mục `### 3.x <Tên theo việc làm>`:
- Lo việc gì (2–4 câu).
- Các file thuộc module.
- Điểm vào chính (`file:line`) — chỗ bên ngoài gọi vào.
- Phụ thuộc vào module nào, module nào phụ thuộc vào nó.
- Vì sao tách riêng (nếu đọc code thấy lý do).

**4. Các luồng nghiệp vụ chính** — mỗi tình huống sử dụng một mục `### 4.x`, đặt tên theo việc người dùng làm ("Gửi câu hỏi", "Mất mạng giữa chừng"), không theo endpoint hay hàm. Mỗi luồng:
- Sơ đồ mermaid `sequenceDiagram`, người dùng là đối tượng đầu tiên, các bước đi qua module.
- Các bước đánh số. Mỗi bước: việc xảy ra bằng lời thường → hàm thực hiện (`file:line`).
- Các nhánh: lỗi, hủy giữa chừng, đầu vào sai, trường hợp đặc biệt — mỗi nhánh nói điều kiện và người dùng thấy gì.

Luồng khởi động, triển khai, chuyển dữ liệu gom vào mục "Luồng vận hành" ở cuối phần 4.

**5. Các logic chính** — mỗi quy tắc một mục `### 5.x`, đặt tên theo vấn đề ("Hai request ghi cùng lúc", "Model trả lỗi giữa chừng"), không theo file. Mỗi mục:
- **Tình huống** — khi nào xảy ra.
- **Xử lý** — quy tắc cụ thể: điều kiện, thứ tự ưu tiên, con số (giới hạn, timeout, số lần thử lại), kèm `file:line`.
- **Vì sao** — lý do lấy từ comment, spec, hoặc suy luận (ghi rõ nếu là suy luận).
- **Mặt bất lợi** — nếu có.

Phủ đủ các nhóm có trong code: xung đột và đồng thời, lỗi và thử lại, giới hạn và kiểm tra đầu vào, bảo mật và phân quyền, cache và trạng thái, dọn dẹp tài nguyên.

**6. Chỗ code khác hoặc làm thêm so với yêu cầu** — có spec hoặc plan thì đối chiếu, mỗi điểm một dòng: khác gì, `file:line`. Thêm điểm bất thường thấy khi đọc: code không dùng, comment lệch code, giá trị viết cứng, chỗ có vẻ là bug, dữ liệu nhạy cảm bị lộ. Ghi rõ là quan sát khi đọc, chưa chạy thử (không chạy test hay app trừ khi người dùng yêu cầu).

**7. Mỗi file làm gì** — xếp theo module, cùng thứ tự mục 3. Mỗi module một bảng:

| File | Làm gì | Hàm/lớp quan trọng |
|---|---|---|

- *Làm gì*: 1–2 câu.
- *Hàm/lớp quan trọng*: 1–5 cái, mỗi cái `tên` (`file:line`) — việc nó làm.
- Test, cấu hình, tài nguyên tĩnh: gom mỗi loại thành một dòng (vd "`test/` — 26 file, chạy bằng `npm test`").

### Bước 6: Viết bản tổng quan `docs/explain-architecture-overview.md`
Rút từ bản chi tiết, không đọc thêm code. Người đọc là người chưa biết gì về code, muốn hiểu hệ thống trong 10–15 phút. Không có `file:line`, không có tên hàm; tên thành phần người đọc đã biết (tên dịch vụ, database) thì giữ.

File gồm đúng các phần sau, theo thứ tự:

**Đầu file** — một câu "muốn biết chi tiết từng bước, từng file thì đọc bản chi tiết" kèm link; ngày viết.

**1. Hệ thống làm gì** — 3–5 câu lời thường, kèm sơ đồ tổng thể (lấy từ bản chi tiết, có thể rút gọn).

**2. Cách nghĩ về hệ thống này** — các nguyên tắc ở mục "Tư duy thiết kế", mỗi cái 1–2 câu: nguyên tắc là gì và nó giúp được gì. Nếu chỉ nhớ một điều về hệ thống thì đó là điều gì.

**3. Các phần chính** — sơ đồ module khoảng 8 khối trở xuống; mỗi module một gạch đầu dòng: lo việc gì.

**4. Các luồng chính** — 3–6 luồng quan trọng nhất, mỗi luồng kể 3–6 câu theo kiểu "bạn làm A → hệ thống làm B → bạn thấy C". Không cần sơ đồ cho từng luồng; chọn tối đa 1–2 luồng tiêu biểu để vẽ.

**5. Những quy tắc đáng nhớ** — 3–7 quy tắc quan trọng nhất từ mục "Các logic chính", mỗi cái 1–2 câu: gặp tình huống gì thì hệ thống làm gì.

**6. Cần lưu ý** — 3–5 điểm quan trọng nhất từ mục "Chỗ code khác hoặc làm thêm" (bug có thể có, chỗ khác yêu cầu). Không có thì bỏ mục này.

**7. Bắt đầu đọc code từ đâu** — 3–5 file nên mở đầu tiên, theo thứ tự, mỗi file một câu vì sao. (Mục duy nhất được nêu tên file.)

### Bước 7: Tự kiểm tra
- Bản chi tiết: lấy ngẫu nhiên 5 `file:line`, mở code xác nhận đúng chỗ. Mọi module ở mục 3 có mặt ở mục 7; mọi file code nằm trong một bảng ở mục 7. Mục 4 không có mục nào tên là endpoint hay tên hàm; mục 5 không có mục nào tên là tên file.
- Bản tổng quan: không còn `file:line` hay tên hàm (trừ mục 7); mọi ý đều có trong bản chi tiết, không có ý mới; một người chưa biết code đọc mà không phải dừng lại tra từ.
- Cả hai: từ chuyên môn nào xuất hiện lần đầu mà chưa giải thích thì giải thích ngay tại đó.

### Bước 8: Trả lời người dùng
Ngắn: link hai file, số module và số luồng, 2–3 nguyên tắc thiết kế đáng đọc kỹ nhất, các điểm bất thường quan trọng nhất.

## Độ dài
- Bản chi tiết: không giới hạn. Viết đủ để người đọc hiểu hệ thống và cách nghĩ của nó mà không cần hỏi lại. Chi tiết nghĩa là nhiều sự thật kiểm chứng được (bước, điều kiện, con số, `file:line`), không phải nhiều lời.
- Bản tổng quan: ngắn gọn, đọc 10–15 phút; hệ thống lớn thì dài hơn một chút nhưng vẫn chỉ giữ những gì quan trọng nhất.

## Cách viết
- Tiếng Việt (trừ khi người dùng yêu cầu khác), gọi người đọc là "bạn", câu ngắn.
- Việc xảy ra trước bằng lời thường, tên kỹ thuật và `file:line` sau.
- Cụ thể: "thử lại 3 lần, mỗi lần chờ gấp đôi, bắt đầu 500ms (`retry.ts:12`)", không phải "có cơ chế thử lại".

**Ví dụ cùng một ý ở hai bản:**

> **Bản chi tiết (một bước trong luồng):** 3. Hệ thống kiểm tra bạn có quyền dùng agent này không. Không có thì trả lỗi 403 ngay, chưa gọi model. — `checkAgentAccess` (`src/auth.ts:41`)
>
> **Bản tổng quan:** Hệ thống kiểm tra quyền trước khi gọi model, nên người không có quyền bị chặn ngay mà không tốn lượt gọi AI nào.
