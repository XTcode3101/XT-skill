---
name: xt-explain-architecture
description: 'Dùng khi người dùng gọi "xt-explain-architecture", vừa code xong và muốn hiểu agent đã làm gì, cần tài liệu kiến trúc từ code thật (bản tổng quan và bản chi tiết), hỏi "hệ thống này chạy thế nào", "mỗi file làm gì", "agent đã code những gì", hoặc cần file explain-tên-dự-án-architecture.'
---

# XT Explain Architecture — Hệ thống đang chạy thế nào

Người dùng đưa một folder. Skill tự tìm code và tài liệu trong đó, rồi viết **hai file** giải thích hệ thống — lấy từ code thật, tài liệu chỉ để hiểu ý đồ và đối chiếu:

| File | Để làm gì | Ai làm |
|---|---|---|
| `docs/explain-<tên-dự-án>-architecture-overview.md` | **Tổng quan**: hệ thống làm gì, các module chính, các luồng nghiệp vụ chính gắn với module. Ngắn gọn, dễ hiểu. | Một agent (agent chính) |
| `docs/explain-<tên-dự-án>-architecture-detail.md` | **Chi tiết**: như trên nhưng đầy đủ hơn, thêm tư duy thiết kế, các logic chính (xung đột, auth, lỗi, giới hạn…), nhiệm vụ file và folder, chỗ code khác yêu cầu. Vẫn viết cho người đọc dễ hiểu; `file:line` để ở những chỗ quan trọng cho ai muốn mở code kiểm. | Các subagent đọc, agent chính gộp và viết |

**Đặt tên file:** `<tên-dự-án>` viết thường, không dấu, nối bằng gạch ngang (vd folder `XT Shop` → `xt-shop`). Lấy theo thứ tự:
1. Tên người dùng nói trong yêu cầu.
2. Tên folder được giải thích (là gốc repo thì lấy tên repo).
3. Tên folder quá chung chung (`src`, `app`, `backend`, `project`…): lấy tên trong file build (`package.json`, `pyproject.toml`…) hoặc tiêu đề README.

Hai bản luôn dùng cùng một tên, vd `explain-xt-shop-architecture-overview.md` và `explain-xt-shop-architecture-detail.md`. Các skill khác tìm file theo mẫu này nên không tự đổi kiểu tên.

Người đọc đã biết mình yêu cầu gì. Giá trị của hai bản nằm ở **những gì agent tự quyết khi code**: cách chia module, cách các tình huống sử dụng chạy qua code, các quy tắc xử lý lỗi và xung đột.

## Quy trình

### Bước 1: Tìm đầu vào trong folder
- Folder là thứ người dùng chỉ; không chỉ thì lấy dự án hiện tại.
- **Tài liệu:** README, `docs/`, spec và plan (`docs/superpowers/specs|plans/`, `PLAN.md`…), `explain-*-plan*.md` (hoặc tên cũ `explain-plan*.md`), các file `.md` mô tả kiến trúc. Nhiều spec qua nhiều đợt thì lấy các spec còn hiệu lực, bỏ spec đã bị thay.
- **Code:** cây thư mục, điểm vào (main, server, router, màn hình, CLI), file cấu hình build và dependency. Bỏ qua thư viện, file build, file sinh tự động.
- Folder có nhiều phần lớn (backend, frontend, nhiều service) thì làm cả folder, mỗi phần là một nhóm module; chỉ hỏi khi folder chứa nhiều dự án không liên quan nhau.
- Không đọc file bí mật (`.env`, khóa, token); chỉ ghi là có tồn tại.

### Bước 2: Viết bản tổng quan (agent chính, một mình)
Đọc tài liệu và đọc lướt code: cấu trúc thư mục, điểm vào, các file chính của từng phần. Đủ để biết hệ thống làm gì, chia những module nào, có những luồng nào — không cần đọc từng dòng.

`docs/explain-<tên-dự-án>-architecture-overview.md` gồm đúng ba phần:

**1. Hệ thống làm gì** — 3–5 câu lời thường: ai dùng, dùng để làm gì, nằm ở đâu trong hệ thống lớn hơn. Kèm sơ đồ mermaid `flowchart` tổng thể: người dùng, hệ thống, các dịch vụ bên ngoài.

**2. Các module chính** — sơ đồ mermaid các module (khoảng 8 khối trở xuống) và chiều gọi nhau; mỗi module một gạch đầu dòng: tên theo việc nó làm, lo việc gì.

**3. Các luồng nghiệp vụ chính** — mỗi tình huống sử dụng một mục ngắn, đặt tên theo việc người dùng làm ("Gửi câu hỏi", "Mất mạng giữa chừng"), không theo endpoint hay hàm. Mỗi luồng 3–6 câu theo kiểu "bạn làm A → hệ thống làm B → bạn thấy C", ghi rõ **đi qua module nào theo thứ tự nào**. Vẽ sơ đồ `sequenceDiagram` cho 1–2 luồng tiêu biểu.

Đầu file có link sang bản chi tiết và ngày viết. Không có `file:line`, tên hàm hay tên file. Viết như giải thích cho một người mới vào dự án: tránh thuật ngữ, cần thì giải thích ngay; được dùng so sánh đời thường nếu nó giúp hiểu nhanh hơn.

**Danh sách module và luồng ở bản tổng quan là bản đồ để giao việc cho bản chi tiết.**

### Bước 3: Giao việc đọc chi tiết cho subagent
Dùng subagent `code-explorer` (không có thì `Explore` hoặc `general-purpose`). **Ưu tiên giao theo đợt (lần lượt) khi thông tin phần trước là đầu vào cho phần sau**, thay vì lúc nào cũng thả tất cả chạy song song:

- **Khi nên giao lần lượt theo đợt:** Hệ thống lớn hoặc luồng chạy xuyên nhiều module phức tạp — nên giao **Đọc code** (hoặc các module nền tảng) chạy trước để chốt đúng điểm vào, hàm chính và logic; sau đó truyền tóm tắt kết quả này làm ngữ cảnh cho lượt sau (**Đọc luồng** hoặc các module phụ thuộc) để lần luồng chính xác ngay từ đầu, tránh lệch pha.
- **Khi có thể chạy cùng lúc:** Các nhóm module thực sự độc lập nhau (ví dụ frontend và backend tách biệt rõ qua API) có thể giao song song trong một đợt.

| Vai | Số lượng | Làm gì | Lời dặn |
|---|---|---|---|
| **Đọc code** | Một con cho mỗi nhóm module **hiểu được độc lập** | Đọc dọc từng module, từng file: trách nhiệm, điểm vào, logic và quy tắc, nhiệm vụ từng file và folder, mẫu lặp lại, điểm bất thường. | `code-reader-prompt.md` |
| **Đọc luồng** | 1 con (dự án nhỏ/vừa) hoặc **chia nhiều con theo nhóm luồng/miền nghiệp vụ** (hệ thống lớn) | Lần ngang từng luồng nghiệp vụ được giao từ điểm vào xuyên qua các module tới kết quả: các bước, các nhánh, chỗ chuyển giao giữa module. | `flow-reader-prompt.md` |

**Chia nhóm module cho hợp lý:**
- Một nhóm là trọn một hoặc vài module hay gọi nhau, đủ lớn để đáng một agent. Ranh giới tự nhiên: backend và frontend, các service riêng, các package riêng.
- Ít nhóm mà mỗi nhóm đủ lớn tốt hơn nhiều nhóm vụn. Dự án nhỏ thì một con đọc code là đủ.
- Module gọi chéo nhau dày đặc thì để chung một nhóm, đừng cắt.

Không gọi được subagent thì agent chính tự làm cả hai vai, theo đúng hai file lời dặn.

### Bước 4: Gộp, kiểm tra chéo, hỏi lại
- **Đối chiếu hai vai:** hàm mà luồng đi qua phải có trong kết quả đọc code, đúng file, đúng việc. Lệch nhau thì hỏi lại bên liên quan.
- **Kiểm `file:line`:** với kết quả của từng subagent, mở code kiểm 3 `file:line` bất kỳ. Sai từ 1 cái trở lên thì giao lại phần đó, kèm chỗ sai.
- Ý thiếu `file:line`, hoặc ý về logic và điểm bất thường mà nghe chưa chắc: gửi lại subagent xác minh; không xác minh được thì bỏ.
- Luồng bị sót (có trong bản đồ, hoặc lộ ra từ điểm vào bên đọc code tìm thấy) thì giao bổ sung. Gom câu hỏi cho mỗi subagent vào một lượt.
- Kết quả chi tiết cho thấy bản tổng quan sai hoặc thiếu (module chia sai, luồng đi sai thứ tự) thì sửa bản tổng quan cho khớp.

### Bước 5: Viết bản chi tiết
Agent chính tổng hợp và **viết lần lượt từng mục theo thứ tự** (mục trước làm nền cho mục sau: từ Bối cảnh & Yêu cầu → Tư duy thiết kế & Module → Luồng nghiệp vụ → Logic chính → Điểm bất thường & Bảng file), để thông tin ở phần sau kế thừa tự nhiên từ phần trước, không bị rời rạc hay lặp ý.

`docs/explain-<tên-dự-án>-architecture-detail.md` dùng các mục lớn dưới đây làm khung (theo thứ tự). **Đây chỉ là khung mục lớn** — cách trình bày chi tiết bên trong mỗi mục (đoạn văn giải thích, bảng, sơ đồ Mermaid, danh sách đánh số hay gạch đầu dòng) linh hoạt theo độ phức tạp của hệ thống và kết quả subagent trả về, ưu tiên **trình bày đẹp, thoáng mắt, dễ đọc**, không ép khuôn gạch đầu dòng cứng nhắc.

**Đầu file** — link sang bản tổng quan; folder đã đọc; ngày viết; link tương đối tới các tài liệu đã dùng; mục lục.

Mỗi phần mở đầu bằng 1–2 câu tóm ý của phần đó, rồi mới vào chi tiết.

**0. Bạn đã yêu cầu gì** — tóm tắt các yêu cầu chính từ spec, plan, README. Không có tài liệu nào nói rõ thì suy từ code và ghi rõ là suy ra.

**1. Hệ thống làm gì** — một đoạn ngắn: ai dùng, dùng để làm gì, nằm ở đâu trong hệ thống lớn hơn (gọi ai, ai gọi nó), các dịch vụ bên ngoài và vai trò của chúng. Kèm sơ đồ tổng thể.

**2. Tư duy thiết kế** — 3–5 nguyên tắc cốt lõi giải thích **vì sao code có hình dạng như hiện nay**. Rút từ các mẫu lặp lại mà bên đọc code báo về và cách các luồng được tổ chức — không dựng nguyên tắc từ một chỗ lẻ. Mỗi nguyên tắc một đoạn ngắn (3–5 câu) trả lời: nguyên tắc là gì (vd "Server không giữ trạng thái: mọi thứ cần cho một lượt chat đều đi kèm request"), vì sao chọn, cái giá phải trả, và khi sửa code phải tôn trọng điều gì. Cuối đoạn ghi 1–2 chỗ thể hiện trong code (`file:line`). Lý do là suy luận thì ghi rõ.

**3. Các module chính** — sơ đồ mermaid các module và chiều phụ thuộc, rồi mỗi module một mục `### 3.x <Tên theo việc làm>`: lo việc gì (2–3 câu); nằm ở folder nào; làm việc với module nào; vì sao tách riêng (nếu thấy lý do); điểm vào chính (`file:line`).

**4. Các luồng nghiệp vụ chính** — mỗi tình huống sử dụng (hoặc nhóm luồng nếu hệ thống lớn) một mục `### 4.x`, khớp tên với bản tổng quan. Trình bày sao cho dễ theo dõi nhất (có thể kết hợp sơ đồ `sequenceDiagram` / `flowchart`, đoạn văn dẫn dắt, các bước chính đi qua từng module và các nhánh quan trọng như lỗi, phân quyền, hủy giữa chừng, đầu vào sai). Thêm `file:line` ở các chỗ quyết định hoặc chuyển giao giữa module. Luồng khởi động, triển khai, chuyển dữ liệu gom vào mục "Luồng vận hành" ở cuối phần này.

**5. Các logic chính** — những quy tắc người đọc cần biết để hiểu hành vi hệ thống hoặc sửa code an toàn; bỏ các kiểm tra vặt. Có thể nhóm theo chủ đề thực tế trong code (xung đột và đồng thời, xác thực và phân quyền, lỗi và thử lại, giới hạn và kiểm tra đầu vào, cache và trạng thái, dọn dẹp tài nguyên...). Đặt tên mục `### 5.x` theo vấn đề ("Hai request ghi cùng lúc", "Người chưa đăng nhập gọi API"), không theo tên file; giải thích rõ tình huống, cách hệ thống xử lý (kèm con số cụ thể nếu có: giới hạn, timeout, số lần thử lại), lý do/đánh đổi nếu thấy, và gắn `file:line` để đối chiếu. Cách trình bày tự chọn (đoạn văn, bảng tóm tắt quy tắc, hoặc sơ đồ trạng thái) tùy độ phức tạp.

**6. Chỗ code khác yêu cầu và điểm bất thường** — đối chiếu với tài liệu: mỗi điểm một dòng, khác gì, `file:line`. Thêm điểm bất thường đáng chú ý: chỗ có vẻ là bug, dữ liệu nhạy cảm bị lộ, comment lệch code, code không dùng, giá trị viết cứng — quan trọng nhất lên trước. Ghi rõ là quan sát khi đọc, chưa chạy thử (không chạy test hay app trừ khi người dùng yêu cầu). Không có gì thì ghi "Không thấy".

**7. Nhiệm vụ các file và folder** — xếp theo module, cùng thứ tự phần 3:
- Mỗi folder chính một dòng: chứa gì, thuộc module nào.
- Mỗi module một bảng `| File | Làm gì |`: mỗi file 1 câu, kèm 1–3 hàm/lớp quan trọng nhất trong cùng ô (`tên` — việc nó làm). File nhỏ cùng loại (helper, kiểu dữ liệu, hằng số) gom thành một dòng.
- Test, cấu hình, tài nguyên tĩnh: gom mỗi loại một dòng (vd "`test/` — 26 file, chạy bằng `npm test`").

Đã có hai bản của cùng dự án thì cập nhật (giữ phần còn đúng, sửa phần code đã đổi). Chúng còn mang tên cũ (`explain-architecture-overview.md`, `explain-architecture-detail.md`) thì đổi sang tên mới, sửa mọi link trỏ tới chúng, không để lại hai bản song song. Không có `docs/` thì tạo.

### Bước 6: Tự kiểm tra
- **Bản chi tiết:** lấy ngẫu nhiên 5 `file:line`, mở code xác nhận đúng chỗ. Mọi module ở phần 3 có mặt ở phần 7; mọi file code đều có chỗ ở phần 7 (riêng hoặc trong một dòng gom). Phần 4 không có mục nào tên là endpoint hay tên hàm; phần 5 không có mục nào tên là tên file. Đọc lướt từng phần: câu nào dày tên kỹ thuật mà thiếu lời giải thích thì viết lại.
- **Bản tổng quan:** không có `file:line`, tên hàm hay tên file; module và luồng khớp bản chi tiết; người chưa biết code đọc mà không phải dừng lại tra từ.
- **Cả hai:** từ chuyên môn nào xuất hiện lần đầu mà chưa giải thích thì giải thích ngay tại đó.

### Bước 7: Trả lời người dùng
Ngắn: link hai file, số module và số luồng, 2–3 điều đáng đọc kỹ nhất (nguyên tắc thiết kế hoặc logic quan trọng), các điểm bất thường quan trọng nhất.

## Cách viết
Cả hai bản viết cho **người đọc dễ hiểu**, bản chi tiết chỉ khác là đầy đủ hơn chứ không khó đọc hơn.
- Tiếng Việt (trừ khi người dùng yêu cầu khác), gọi người đọc là "bạn", câu ngắn, mỗi câu một ý.
- Kể việc xảy ra bằng lời thường trước; tên hàm, tên file và `file:line` để sau, gọn trong ngoặc, chỉ ở chỗ cần.
- Thuật ngữ nào xuất hiện lần đầu thì giải thích ngay bằng một cụm ngắn.
- Cụ thể: "thử lại 3 lần, mỗi lần chờ gấp đôi" chứ không phải "có cơ chế thử lại".
- Chỉ giữ điều giúp người đọc hiểu hệ thống; gộp ý trùng; bỏ chi tiết vặt.
- **Độ dài:** bản tổng quan ngắn, chỉ giữ điều quan trọng nhất. Bản chi tiết không giới hạn số dòng — dự án lớn thì dài theo — nhưng mỗi mục giữ gọn như hướng dẫn ở trên.

**Ví dụ cùng một ý ở hai bản:**

> **Bản tổng quan:** Hệ thống kiểm tra quyền trước khi gọi model, nên người không có quyền bị chặn ngay mà không tốn lượt gọi AI nào.
>
> **Bản chi tiết (một bước trong luồng):** 3. Hệ thống kiểm tra bạn có quyền dùng agent này không. Không có thì trả lỗi 403 ngay, chưa gọi model. — Cổng xác thực — `checkAgentAccess` (`src/auth.ts:41`)
