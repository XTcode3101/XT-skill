---
name: xt-explain-architecture
description: 'Dùng khi người dùng gọi "xt-explain-architecture", vừa code xong và muốn hiểu agent đã làm gì, cần tài liệu kiến trúc từ code thật (bản tổng quan và bản chi tiết), hỏi "hệ thống này chạy thế nào", "mỗi file làm gì", "agent đã code những gì", hoặc cần file explain-architecture.'
---

# XT Explain Architecture — Agent đã làm gì

Sau khi agent code xong, người dùng cần biết **hệ thống thật sự đang chạy thế nào** — lấy từ code, không lấy từ plan. Họ đã biết mình yêu cầu gì; thứ họ chưa biết là **những gì agent tự quyết khi code**: tư duy đằng sau cách làm, cách chia module, cách các tình huống sử dụng chạy qua code, các quy tắc xử lý lỗi và xung đột, chỗ code khác hoặc làm thêm so với yêu cầu.

Skill tạo **hai file**:

| File | Để làm gì | Đặc điểm |
|---|---|---|
| `docs/explain-architecture-overview.md` | Nắm bức tranh trong 10–15 phút | Lời thường, có sơ đồ, không có `file:line` hay tên hàm. |
| `docs/explain-architecture-detail.md` | Đọc kỹ để lấy tư duy của hệ thống | Thật chi tiết: tư duy thiết kế, từng bước, từng quy tắc, từng file; mỗi ý có `file:line` làm chứng. |

## Ai làm gì

**Agent chính chỉ điều phối**: lập bản đồ sơ bộ, giao việc, gộp kết quả, kiểm tra chéo, hỏi lại chỗ còn hở, rồi viết hai file. Nó chỉ mở code để kiểm vài `file:line`, không tự đọc dàn trải.

Việc đọc code giao cho **hai subagent chạy song song, mỗi con một vai** (dùng `code-explorer`; không có thì `Explore` hoặc `general-purpose`):

| Vai | Cách đọc | Trả về | Lời dặn |
|---|---|---|---|
| **Đọc code** | Dọc theo từng module, từng file | Trách nhiệm module, điểm vào, phụ thuộc, logic và quy tắc, mỗi file làm gì, mẫu lặp lại, điểm bất thường | `code-reader-prompt.md` |
| **Đọc luồng** | Ngang theo từng tình huống người dùng, từ điểm vào xuyên qua các module tới kết quả | Từng luồng nghiệp vụ: các bước, nhánh lỗi và đặc biệt, chỗ chuyển giao giữa module | `flow-reader-prompt.md` |

Hai vai đọc theo hai hướng khác nhau nên ít trùng việc, và kết quả của bên này dùng để kiểm bên kia: hàm mà luồng đi qua phải khớp với hàm mà bên đọc code mô tả.

**Dự án lớn:** vai "Đọc code" có thể tách thành nhiều subagent, mỗi con một phần — chỉ khi code tách được thành các phần **hiểu được độc lập** (backend và frontend, các service riêng, các package riêng), mỗi phần đủ lớn để đáng một agent. Vai "Đọc luồng" vẫn giữ một con để thấy trọn mỗi luồng. Dự án nhỏ thì giữ đúng hai con.

Không gọi được subagent thì agent chính tự làm cả hai vai, theo đúng hai file lời dặn.

## Quy trình

### Bước 1: Phạm vi và nguồn so sánh
- Phạm vi là thư mục hoặc dự án người dùng chỉ; không chỉ thì lấy dự án hiện tại. Dự án có nhiều phần lớn mà không rõ phần nào thì hỏi.
- Tìm nguồn so sánh: `docs/explain-plan.md`, spec, plan (`docs/superpowers/specs|plans/`). Nhiều spec qua nhiều đợt thì lấy các spec còn hiệu lực, bỏ spec đã bị thay. Không có nguồn nào thì phần "Bạn đã yêu cầu gì" suy từ README hoặc hội thoại, ghi rõ là suy ra.
- Không đọc file bí mật (`.env`, khóa, token); chỉ ghi là có tồn tại.

### Bước 2: Lập bản đồ sơ bộ
Chỉ đủ để giao việc, không đọc sâu nội dung code:
- Xem cây thư mục, tên các điểm vào (main, server, router, CLI, màn hình), file cấu hình build, README.
- Chia code thành **module theo trách nhiệm** (không nhất thiết theo thư mục); ghi file của từng module.
- Liệt kê **các luồng nghiệp vụ dự kiến** từ route, màn hình, lệnh CLI, spec — đặt tên theo việc người dùng làm. Người dùng cuối luôn là đối tượng đầu tiên của luồng, kể cả khi đi qua hệ thống trung gian; thao tác của admin cũng là luồng người dùng.

### Bước 3: Giao việc
Điền hai file lời dặn với bản đồ module và danh sách luồng dự kiến, giao cả hai trong **một lượt** để chạy cùng lúc. Nếu tách vai "Đọc code" thành nhiều phần thì giao luôn trong cùng lượt đó.

### Bước 4: Gộp, kiểm tra chéo và hỏi lại
- **Đối chiếu hai vai:** mỗi bước luồng nhắc tới hàm nào thì hàm đó phải có trong kết quả đọc code (đúng file, đúng việc). Lệch nhau thì hỏi lại bên liên quan.
- **Kiểm `file:line`:** với kết quả của từng subagent, mở code kiểm 3 `file:line` bất kỳ. Sai từ 1 cái trở lên thì giao lại phần đó, kèm chỗ sai.
- Ý thiếu `file:line`, hoặc ý về logic và điểm bất thường mà nghe chưa chắc: gửi lại subagent xác minh; không xác minh được thì bỏ.
- Luồng mà bên đọc luồng bỏ sót (có trong danh sách dự kiến hoặc lộ ra từ điểm vào bên đọc code tìm thấy) thì giao bổ sung. Gom các câu hỏi cho mỗi subagent vào một lượt.

### Bước 5: Viết bản chi tiết
Viết bản chi tiết trước; bản tổng quan rút từ đây ra. Không có `docs/` thì tạo. Đã có file cùng phạm vi thì cập nhật (giữ phần còn đúng, sửa phần code đã đổi); khác phạm vi thì thêm phạm vi vào tên cả hai file (`explain-architecture-<phạm-vi>-detail.md`, `...-overview.md`).

`docs/explain-architecture-detail.md` gồm đúng các phần sau, theo thứ tự:

**Đầu file** — link sang bản tổng quan; phạm vi đã đọc; ngày viết; link tương đối tới spec, plan, explain-plan nếu có; câu "mọi `file:line` lấy từ code tại thời điểm viết"; mục lục.

**0. Bạn đã yêu cầu gì** — 3–7 gạch đầu dòng, mỗi dòng một yêu cầu chính.

**1. Hệ thống làm gì** — một đoạn lời thường: ai dùng, dùng để làm gì, nằm ở đâu trong hệ thống lớn hơn (gọi ai, ai gọi nó). Kèm sơ đồ mermaid `flowchart` tổng thể: người dùng, hệ thống, các dịch vụ bên ngoài.

**2. Tư duy thiết kế** — 3–7 nguyên tắc cốt lõi giải thích **vì sao code có hình dạng như hiện nay**; đọc xong, người đọc nghĩ được như người thiết kế. Rút từ các mẫu lặp lại mà bên đọc code báo về, kết hợp với cách các luồng được tổ chức — không dựng nguyên tắc từ một chỗ lẻ. Mỗi nguyên tắc một mục:
- **Nguyên tắc** — một câu (vd "Server không giữ trạng thái: mọi thứ cần cho một lượt chat đều đi kèm request").
- **Vì sao** — vấn đề nó giải quyết (từ spec, comment, hoặc suy luận — ghi rõ nếu là suy luận).
- **Thể hiện ở đâu** — 2–4 chỗ cụ thể (`file:line`).
- **Cái giá** — điều trở nên khó hơn vì nguyên tắc này.
- **Khi sửa code** — muốn thêm hoặc sửa tính năng thì phải tôn trọng điều gì.

**3. Các module chính** — sơ đồ mermaid các module và chiều phụ thuộc, rồi mỗi module một mục `### 3.x <Tên theo việc làm>`: lo việc gì (2–4 câu); các file; điểm vào chính (`file:line`); phụ thuộc vào ai, ai phụ thuộc vào nó; vì sao tách riêng (nếu thấy lý do).

**4. Các luồng nghiệp vụ chính** — mỗi tình huống sử dụng một mục `### 4.x`, đặt tên theo việc người dùng làm ("Gửi câu hỏi", "Mất mạng giữa chừng"), không theo endpoint hay hàm. Mỗi luồng:
- Sơ đồ mermaid `sequenceDiagram`, người dùng là đối tượng đầu tiên, các bước đi qua module.
- Các bước đánh số; mỗi bước: việc xảy ra bằng lời thường → hàm thực hiện (`file:line`).
- Các nhánh: lỗi, hủy giữa chừng, đầu vào sai, trường hợp đặc biệt — mỗi nhánh nói điều kiện và người dùng thấy gì.

Luồng khởi động, triển khai, chuyển dữ liệu gom vào mục "Luồng vận hành" ở cuối phần này.

**5. Các logic chính** — mỗi quy tắc một mục `### 5.x`, đặt tên theo vấn đề ("Hai request ghi cùng lúc", "Model trả lỗi giữa chừng"), không theo file. Mỗi mục: **Tình huống** (khi nào xảy ra) → **Xử lý** (điều kiện, thứ tự ưu tiên, con số như giới hạn, timeout, số lần thử lại; kèm `file:line`) → **Vì sao** → **Mặt bất lợi** (nếu có). Phủ đủ các nhóm có trong code: xung đột và đồng thời, lỗi và thử lại, giới hạn và kiểm tra đầu vào, bảo mật và phân quyền, cache và trạng thái, dọn dẹp tài nguyên.

**6. Chỗ code khác hoặc làm thêm so với yêu cầu** — đối chiếu với spec/plan nếu có, mỗi điểm một dòng: khác gì, `file:line`. Thêm điểm bất thường: code không dùng, comment lệch code, giá trị viết cứng, chỗ có vẻ là bug, dữ liệu nhạy cảm bị lộ. Ghi rõ là quan sát khi đọc, chưa chạy thử (không chạy test hay app trừ khi người dùng yêu cầu).

**7. Mỗi file làm gì** — xếp theo module, cùng thứ tự phần 3. Mỗi module một bảng `| File | Làm gì | Hàm/lớp quan trọng |`: *làm gì* 1–2 câu; *hàm/lớp quan trọng* 1–5 cái, mỗi cái `tên` (`file:line`) — việc nó làm. Test, cấu hình, tài nguyên tĩnh: gom mỗi loại một dòng (vd "`test/` — 26 file, chạy bằng `npm test`").

### Bước 6: Viết bản tổng quan
Rút từ bản chi tiết, không đọc thêm code, không thêm ý mới. Người đọc chưa biết gì về code, muốn hiểu hệ thống trong 10–15 phút. Không có `file:line`, tên hàm hay tên file; tên thành phần người đọc đã biết (tên dịch vụ, database) thì giữ.

`docs/explain-architecture-overview.md` gồm đúng các phần sau, theo thứ tự:

**Đầu file** — câu "muốn biết chi tiết từng bước, từng file thì đọc bản chi tiết" kèm link; ngày viết.

**1. Hệ thống làm gì** — 3–5 câu lời thường, kèm sơ đồ tổng thể (có thể rút gọn từ bản chi tiết).

**2. Cách nghĩ về hệ thống này** — các nguyên tắc thiết kế, mỗi cái 1–2 câu: nguyên tắc là gì và nó giúp được gì. Kết bằng một câu: nếu chỉ nhớ một điều về hệ thống thì đó là điều gì.

**3. Các phần chính** — sơ đồ module khoảng 8 khối trở xuống; mỗi module một gạch đầu dòng: lo việc gì.

**4. Các luồng chính** — 3–6 luồng quan trọng nhất, mỗi luồng 3–6 câu theo kiểu "bạn làm A → hệ thống làm B → bạn thấy C". Vẽ sơ đồ cho 1–2 luồng tiêu biểu.

**5. Những quy tắc đáng nhớ** — 3–7 quy tắc quan trọng nhất, mỗi cái 1–2 câu: gặp tình huống gì thì hệ thống làm gì.

**6. Cần lưu ý** — 3–5 điểm quan trọng nhất về chỗ code khác yêu cầu hoặc có thể là bug. Không có thì bỏ phần này.

### Bước 7: Tự kiểm tra
- **Bản chi tiết:** lấy ngẫu nhiên 5 `file:line`, mở code xác nhận đúng chỗ. Mọi module ở phần 3 có mặt ở phần 7; mọi file code nằm trong một bảng ở phần 7. Phần 4 không có mục nào tên là endpoint hay tên hàm; phần 5 không có mục nào tên là tên file.
- **Bản tổng quan:** không còn `file:line`, tên hàm hay tên file; mọi ý đều có trong bản chi tiết; người chưa biết code đọc mà không phải dừng lại tra từ.
- **Cả hai:** từ chuyên môn nào xuất hiện lần đầu mà chưa giải thích thì giải thích ngay tại đó.

### Bước 8: Trả lời người dùng
Ngắn: link hai file, số module và số luồng, 2–3 nguyên tắc thiết kế đáng đọc kỹ nhất, các điểm bất thường quan trọng nhất.

## Cách viết
- Tiếng Việt (trừ khi người dùng yêu cầu khác), gọi người đọc là "bạn", câu ngắn.
- Việc xảy ra trước bằng lời thường, tên kỹ thuật và `file:line` sau.
- Cụ thể: "thử lại 3 lần, mỗi lần chờ gấp đôi, bắt đầu 500ms (`retry.ts:12`)", không phải "có cơ chế thử lại".
- **Độ dài:** bản chi tiết không giới hạn — chi tiết nghĩa là nhiều sự thật kiểm chứng được (bước, điều kiện, con số, `file:line`), không phải nhiều lời. Bản tổng quan đọc được trong 10–15 phút; hệ thống lớn thì dài hơn chút nhưng chỉ giữ điều quan trọng nhất.

**Ví dụ cùng một ý ở hai bản:**

> **Bản chi tiết (một bước trong luồng):** 3. Hệ thống kiểm tra bạn có quyền dùng agent này không. Không có thì trả lỗi 403 ngay, chưa gọi model. — `checkAgentAccess` (`src/auth.ts:41`)
>
> **Bản tổng quan:** Hệ thống kiểm tra quyền trước khi gọi model, nên người không có quyền bị chặn ngay mà không tốn lượt gọi AI nào.
