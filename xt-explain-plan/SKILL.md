---
name: xt-explain-plan
description: 'Dùng khi người dùng gọi "xt-explain-plan", muốn hiểu agent sắp làm gì trước khi code, nói "plan/spec khó đọc", "giải thích plan cho dễ hiểu", "bạn sẽ làm những gì", "logic của plan là gì", hoặc cần file explain-tên-dự-án-plan.md trước khi duyệt plan.'
---

# XT Explain Plan — Agent sắp làm gì

Spec và plan viết cho agent làm theo. `explain-<tên-dự-án>-plan.md` viết cho **người duyệt**: đọc xong, họ hiểu agent sắp xây gì, chia thành những module nào, các luồng nghiệp vụ sẽ chạy qua module ra sao, và agent đã tự quyết những gì.

Người đọc đã biết mình yêu cầu gì. Giá trị của bản này nằm ở **những điều họ chưa biết**: cách agent hiểu yêu cầu, tư duy đằng sau thiết kế, các quy tắc nó tự đặt ra, chỗ nó làm khác hoặc làm thêm.

Bản này dùng **cùng khung** với bản chi tiết của `xt-explain-architecture` (trừ phần file/folder), để sau khi code xong đặt hai bản cạnh nhau là thấy agent có làm đúng như đã giải thích không.

**Người đọc mặc định:** biết dự án dùng để làm gì, chưa đọc plan, chưa đọc code.

## Quy trình

### Bước 1: Tìm đầu vào
- Người dùng đưa file plan thì dùng file đó. Đưa folder (hoặc không đưa gì) thì tự tìm plan mới nhất trong `docs/superpowers/plans/`, `docs/plans/`, `PLAN.md`, hoặc plan vừa bàn trong hội thoại. Nhiều plan mà không rõ cái nào thì hỏi.
- Tìm spec mà plan dẫn tới. Spec chung cho nhiều plan thì chỉ lấy mục của plan này cùng các ràng buộc chung.
- Xem nhanh code và tài liệu hiện có (README, `docs/`) để biết hệ thống đang thế nào và plan sẽ chạm vào đâu.
- Plan chỉ toàn tên hàm và test, không nói rõ quy tắc: lấy quy tắc từ mục Review Focus, các assertion trong test, và code liên quan.
- Plan đã được làm một phần hoặc toàn bộ: ghi tình trạng ở đầu file, vẫn giải thích theo plan; chỗ code thật khác plan ghi ở phần 6. Muốn giải thích theo code thì gợi ý chạy `xt-explain-architecture`.

### Bước 2: Đọc
**Agent chính tự đọc hết.** Spec và plan là văn bản liền mạch; một người đọc trọn thì nắm mạch tốt nhất, và người viết bản giải thích cần tự hiểu toàn bộ.

Chỉ giao subagent khi **có nhiều plan lớn, độc lập nhau** (mỗi plan lo một phần riêng, ít tham chiếu chéo) mà đọc hết một mình quá nặng. Khi đó: agent chính tự đọc spec; mỗi plan giao một subagent (`Explore` hoặc `general-purpose`), giao trong một lượt; subagent trả về dữ kiện gọn kèm số task — thành phần được tạo hoặc sửa, hành vi người dùng thấy được, quy tắc và con số plan đặt ra, chỗ plan khác hoặc vượt spec; không chép tên hàm, đường dẫn, code. Agent chính gộp, đối chiếu với spec, rồi tự viết.

### Bước 3: Phân loại từng ý

| Loại | Đưa vào |
|---|---|
| Người dùng đã yêu cầu | Phần 0, một dòng |
| Agent tự quyết (cách chia, nguyên tắc, quy tắc, xử lý lỗi và xung đột, auth, giới hạn, mặc định) | Phần 2–5, giải thích đủ |
| Chi tiết triển khai (tên hàm, chữ ký, đường dẫn file, tên test, thứ tự task, câu commit) | Không đưa vào |

- **Đã yêu cầu hay tự quyết:** hội thoại hoặc spec ghi người dùng đã chốt, hoặc spec nêu là mục tiêu/yêu cầu → đã yêu cầu. Cơ chế, con số, quy tắc mà spec/plan tự đề ra để đạt mục tiêu (kể cả mục đánh dấu [Đề xuất]) → tự quyết.
- **Quy tắc có từ trước:** chỉ đưa vào khi nó ảnh hưởng tới hành vi mới, ghi "(giữ như cũ)".
- Tên lệnh, tên cấu hình người đọc sẽ tự gõ, và tên thành phần người đọc đã biết (tên dịch vụ, database): giữ nguyên, kèm công dụng ở lần đầu.

### Bước 4: Viết `docs/explain-<tên-dự-án>-plan.md`
**Đặt tên file:** `<tên-dự-án>` viết thường, không dấu, nối bằng gạch ngang (vd folder `XT Shop` → `xt-shop`). Lấy theo thứ tự:
1. Tên người dùng nói trong yêu cầu.
2. Tên folder gốc của dự án mà plan thuộc về (là gốc repo thì lấy tên repo).
3. Tên folder quá chung chung (`src`, `app`, `backend`, `project`…): lấy tên trong file build (`package.json`, `pyproject.toml`…) hoặc tiêu đề README.

Dùng đúng tên mà `xt-explain-architecture` dùng cho dự án này, để các bản giải thích nằm cạnh nhau (vd `explain-xt-shop-plan.md`, `explain-xt-shop-architecture-overview.md`).

Không có `docs/` thì để cạnh file plan. Đã có file cùng tên: link plan ở đầu file trùng thì cập nhật, khác thì tạo `explain-<tên-dự-án>-plan-<chủ-đề>.md`. Bản của cùng plan còn mang tên cũ (`explain-plan.md`, `explain-plan-<chủ-đề>.md`) thì đổi sang tên mới, sửa mọi link trỏ tới nó, rồi cập nhật.

File gồm đúng các phần sau, theo thứ tự:

**Đầu file** — link tương đối tới plan và spec; câu "khi khác nhau thì plan và spec là bản đúng"; tình trạng (chưa làm / đang làm / đã làm).

Mỗi phần mở đầu bằng 1–2 câu tóm ý.

**0. Bạn đã yêu cầu gì** — 3–5 gạch đầu dòng, mỗi dòng một yêu cầu chính.

**1. Hệ thống làm gì** — 2–4 câu lời thường: làm xong thì ai dùng, dùng để làm gì, khác bây giờ chỗ nào.

**2. Tư duy thiết kế** — 2–4 nguyên tắc cốt lõi mà plan dựa vào, mỗi cái 1–2 câu: nguyên tắc là gì, vì sao chọn, đánh đổi gì. Plan nhỏ chỉ sửa một chỗ mà không có nguyên tắc nào đáng nói thì bỏ phần này.

**3. Các module chính** — sơ đồ mermaid `flowchart` khoảng 8 khối trở xuống, nhãn bằng lời thường; đánh dấu module mới, module bị sửa, module giữ nguyên. Dưới sơ đồ, mỗi module một gạch đầu dòng: *lo việc gì* (một câu), *vì sao agent tách riêng* (nếu không hiển nhiên). Gọi module theo việc nó làm ("Kho ghi nhớ"), không theo tên file.

**4. Các luồng nghiệp vụ chính** — mỗi tình huống sử dụng một mục nhỏ, đặt tên theo việc người dùng làm ("Gửi tin nhắn", "Mất mạng rồi kết nối lại"), không theo endpoint hay hàm. Mỗi luồng:
- Lời kể 3–6 câu "bạn làm A → hệ thống làm B → bạn thấy C", ghi rõ **đi qua module nào theo thứ tự nào**, kể cả nhánh lỗi quan trọng nhất.
- Sơ đồ mermaid `sequenceDiagram` (người dùng là đối tượng đầu tiên) cho luồng nhiều bước; luồng ngắn hoặc luồng vận hành (chuyển dữ liệu, cài đặt) chỉ cần lời kể.

**5. Các logic chính** — mỗi quy tắc agent tự đặt một mục nhỏ, đặt tên theo vấn đề ("Hai người cùng sửa một lúc", "Người chưa đăng nhập gọi API", "Vượt giới hạn 50 ghi nhớ"). Mỗi mục 2–4 câu: gặp tình huống gì → hệ thống xử lý thế nào → vì sao chọn cách này, mặt bất lợi nếu có. Chỉ giữ quy tắc người duyệt cần biết, bỏ kiểm tra vặt. Rà các nhóm plan có đụng tới: xung đột và đồng thời, xác thực và phân quyền, lỗi và thử lại, giới hạn và kiểm tra đầu vào, dữ liệu cũ và chuyển đổi.

**6. Chỗ agent làm khác hoặc làm thêm so với yêu cầu** — mỗi điểm một dòng: làm gì, vì sao. Thêm các mâu thuẫn hoặc chỗ thiếu trong plan/spec. Không có thì ghi "Không có".

### Bước 5: Tự kiểm tra
- Đọc lại như người chưa thấy plan: từ nào bắt họ dừng lại thì giải thích tại lần đầu xuất hiện, hoặc thay bằng lời thường.
- Còn đường dẫn file code, chữ ký hàm, tên test, số task thì xóa.
- Đối chiếu ngược: mọi module, luồng, quy tắc quan trọng trong plan đều có mặt; luồng nào cũng nói rõ đi qua module nào; con số và hành vi khớp plan; không có tính năng plan không có.
- Plan mâu thuẫn hoặc thiếu thì **không tự sửa plan**; ghi ở phần 6 và báo người dùng.

### Bước 6: Trả lời người dùng
Ngắn: link file, 1–2 quyết định của agent đáng đọc kỹ nhất, và vấn đề trong plan (nếu có).

## Cách viết
Viết cho **người đọc dễ hiểu**, như giải thích cho người duyệt chưa đọc plan.
- Tiếng Việt (trừ khi người dùng yêu cầu khác), gọi người đọc là "bạn", câu ngắn, mỗi câu một ý.
- Việc xảy ra trước, tên kỹ thuật sau. Thuật ngữ xuất hiện lần đầu thì giải thích ngay bằng một cụm ngắn.
- Cụ thể. "Tăng bảo mật" không giúp ai hiểu; "người chỉ có mật khẩu chat thì không mở được trang quản trị" thì có.
- Nói cả mặt bất lợi: thứ gì mất, thứ gì phải làm tay.
- **Độ dài:** không giới hạn — dự án lớn thì dài theo. Ngắn gọn nghĩa là mỗi câu giúp người đọc hiểu agent sắp làm gì và ý trùng được gộp; không có nghĩa là cắt bớt module, luồng hay quy tắc quan trọng.

**Ví dụ chuyển một ý:**

> **Plan:** `store.add({userId}, text, agent)` dùng `updateOne` với điều kiện `facts.49` không tồn tại và `key` chưa có, kèm upsert; trùng khóa thì đọc lại để phân biệt `duplicate`/`limit`.
>
> **Bản giải thích (phần 5 — "Hai tab cùng ghi nhớ một lúc"):** Bạn mở hai tab, hai agent cùng ghi nhớ cho bạn. Hệ thống kiểm tra "câu này chưa có" và "chưa đủ 50 ghi nhớ" ngay trong cùng một lần ghi, nên không bao giờ vượt 50 hay bị trùng. Ghi nhớ thứ 51 bị từ chối chứ không đè lên cái cũ.
