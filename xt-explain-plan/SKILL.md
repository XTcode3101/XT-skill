---
name: xt-explain-plan
description: 'Dùng khi người dùng gọi "xt-explain-plan", muốn hiểu agent sắp làm gì trước khi code, nói "plan/spec khó đọc", "giải thích plan cho dễ hiểu", "bạn sẽ làm những gì", "logic của plan là gì", hoặc cần file explain-plan.md trước khi duyệt plan.'
---

# XT Explain Plan — Agent sắp làm gì

Spec và plan viết cho agent làm theo. `explain-plan.md` viết cho **người duyệt**: đọc xong, họ hiểu agent sắp xây cái gì, chia thành những phần nào, các tình huống sử dụng sẽ chạy ra sao, và agent đã tự quyết những gì.

Người đọc đã biết mình yêu cầu gì. Giá trị của bản này nằm ở **những điều họ chưa biết**: cách agent hiểu yêu cầu, cách nó chia hệ thống, các quy tắc nó tự đặt ra, chỗ nó làm khác hoặc làm thêm.

**Người đọc mặc định:** biết dự án dùng để làm gì, chưa đọc plan, chưa đọc code.

## Quy trình

### Bước 1: Tìm nguồn
- Đọc plan và phần spec liên quan. Spec chung cho nhiều plan thì chỉ lấy mục của plan này cùng các ràng buộc chung.
- Người dùng không chỉ file thì lấy plan mới nhất trong `docs/superpowers/plans/`, `docs/plans/`, `PLAN.md`, hoặc plan vừa bàn trong hội thoại. Nhiều plan mà không rõ cái nào thì hỏi.
- Xem nhanh code và tài liệu hiện có để biết hệ thống đang thế nào.
- Plan chỉ toàn tên hàm và test, không nói rõ quy tắc: lấy quy tắc từ mục Review Focus, các assertion trong test, và code liên quan.
- Plan đã được làm một phần hoặc toàn bộ: ghi tình trạng ở đầu file, vẫn giải thích theo plan; chỗ code thật khác plan ghi ở mục 5. Muốn giải thích theo code thì gợi ý người dùng chạy `xt-explain-architecture`.

### Bước 2: Đọc
**Mặc định agent chính tự đọc hết.** Spec và plan là văn bản liền mạch; một người đọc trọn thì nắm được mạch tốt nhất.

**Chỉ chia cho nhiều subagent song song khi thật sự hiệu quả hơn**, tức là cả hai điều sau đều đúng:
1. Tự đọc hết sẽ quá dài hoặc quá nặng để giữ trọn trong đầu (vd nhiều plan lớn cùng lúc).
2. Tài liệu tách được thành các khúc **hiểu được độc lập**: mỗi khúc lo một phần riêng, ít tham chiếu chéo sang khúc khác.

Không chia khi các task móc nối chặt vào nhau (task sau dựa trên chi tiết task trước), hoặc khúc nào cũng phải đọc lại phần khác mới hiểu. Không chia theo góc nhìn (module / luồng / logic), vì agent nào cũng phải đọc lại toàn bộ.

Khi chia:
- **Agent chính tự đọc spec** — spec mang ý đồ và yêu cầu, cần nắm trọn.
- Cắt plan **ở ranh giới task**, mỗi khúc là một nhóm task cùng lo một phần; nhiều plan độc lập thì mỗi plan một khúc. Ít khúc mà mỗi khúc đủ lớn tốt hơn nhiều khúc vụn. Dùng subagent `Explore` hoặc `general-purpose`, giao tất cả trong một lượt.
- Mỗi subagent trả về dữ kiện gọn, mỗi ý kèm số task: (a) thành phần được tạo hoặc sửa và việc của nó; (b) hành vi người dùng thấy được; (c) quy tắc, con số, xử lý lỗi và xung đột mà plan đặt ra; (d) chỗ plan khác hoặc vượt spec. Không chép tên hàm, đường dẫn, code.
- Agent chính gộp, đối chiếu với spec, rồi tự viết.

### Bước 3: Phân loại từng ý

| Loại | Đưa vào |
|---|---|
| Người dùng đã yêu cầu | Mục 0, một dòng |
| Agent tự quyết (cách chia, quy tắc, xử lý lỗi và xung đột, giới hạn, mặc định) | Mục 2–4, giải thích đủ |
| Chi tiết triển khai (tên hàm, chữ ký, đường dẫn file, tên test, thứ tự task, câu commit) | Không đưa vào |

- **Đã yêu cầu hay tự quyết:** hội thoại hoặc spec ghi người dùng đã chốt, hoặc spec nêu là mục tiêu/yêu cầu → đã yêu cầu. Cơ chế, con số, quy tắc mà spec/plan tự đề ra để đạt mục tiêu (kể cả mục đánh dấu [Đề xuất]) → tự quyết.
- **Quy tắc có từ trước:** chỉ đưa vào mục 4 khi nó ảnh hưởng tới hành vi mới, ghi "(giữ như cũ)".
- Tên lệnh, tên cấu hình người đọc sẽ tự gõ, và tên thành phần người đọc đã biết (tên dịch vụ, tên database): giữ nguyên, kèm công dụng ở lần đầu.

### Bước 4: Viết `docs/explain-plan.md`
Không có `docs/` thì để cạnh file plan. Đã có file cùng tên: link plan ở đầu file trùng thì cập nhật, khác thì tạo `explain-plan-<chủ-đề>.md`.

File gồm đúng các phần sau, theo thứ tự:

**Đầu file** — link tương đối tới plan và spec; câu "khi khác nhau thì plan và spec là bản đúng"; tình trạng (chưa làm / đang làm / đã làm).

**0. Bạn đã yêu cầu gì** — 3–5 gạch đầu dòng, mỗi dòng một yêu cầu chính.

**1. Hệ thống làm gì** — 2–4 câu lời thường: làm xong thì ai dùng, dùng để làm gì, khác bây giờ chỗ nào.

**2. Các module chính** — sơ đồ mermaid `flowchart` khoảng 8 khối trở xuống, nhãn bằng lời thường. Dưới sơ đồ, mỗi module một gạch đầu dòng: *lo việc gì* (một câu), *vì sao agent tách riêng* (nếu không hiển nhiên). Gọi module theo việc nó làm ("Kho ghi nhớ"), không theo tên file.

**3. Các luồng nghiệp vụ chính** — mỗi tình huống sử dụng một mục nhỏ, đặt tên theo việc người dùng làm ("Gửi tin nhắn", "Mất mạng rồi kết nối lại"), không theo endpoint hay hàm. Mỗi luồng:
- Sơ đồ mermaid `sequenceDiagram` hoặc `flowchart`, người dùng là đối tượng đầu tiên.
- Lời kể "bạn làm A → hệ thống làm B → bạn thấy C", kể cả nhánh lỗi quan trọng nhất.

Chọn các luồng người dùng sản phẩm nhận ra được. Luồng ngắn (vài bước) hoặc luồng vận hành (chuyển dữ liệu, cài đặt) chỉ cần lời kể, không cần sơ đồ.

**4. Các logic chính** — mỗi quy tắc agent tự đặt một mục nhỏ, đặt tên theo vấn đề ("Hai người cùng sửa một lúc", "Vượt giới hạn 50 ghi nhớ"). Mỗi mục: *tình huống* → *hệ thống xử lý thế nào* → *vì sao chọn cách này* → *mặt bất lợi* (nếu có).

**5. Chỗ agent làm khác hoặc làm thêm so với yêu cầu** — mỗi điểm một dòng: làm gì, vì sao. Thêm các mâu thuẫn hoặc chỗ thiếu trong plan/spec. Không có thì ghi "Không có".

### Bước 5: Tự kiểm tra
- Đọc lại như người chưa thấy plan: từ nào bắt họ dừng lại thì giải thích tại lần đầu xuất hiện, hoặc thay bằng lời thường.
- Còn đường dẫn file code, chữ ký hàm, tên test, số task thì xóa.
- Đối chiếu ngược: mọi module, luồng, quy tắc quan trọng trong plan đều có mặt; con số và hành vi khớp plan; không có tính năng plan không có.
- Plan mâu thuẫn hoặc thiếu thì **không tự sửa plan**; ghi ở mục 5 và báo người dùng.

### Bước 6: Trả lời người dùng
Ngắn: link file, 1–2 quyết định của agent đáng đọc kỹ nhất, và vấn đề trong plan (nếu có).

## Độ dài
Không giới hạn số dòng — dự án lớn thì dài theo. Ngắn gọn nghĩa là mỗi câu giúp người đọc hiểu agent sắp làm gì và ý trùng được gộp; không có nghĩa là cắt bớt module, luồng hay quy tắc quan trọng.

## Cách viết
- Tiếng Việt (trừ khi người dùng yêu cầu khác), gọi người đọc là "bạn", câu ngắn, mỗi câu một ý.
- Việc xảy ra trước, tên kỹ thuật sau.
- Cụ thể. "Tăng bảo mật" không giúp ai hiểu; "người chỉ có mật khẩu chat thì không mở được trang quản trị" thì có.
- Nói cả mặt bất lợi: thứ gì mất, thứ gì phải làm tay.

**Ví dụ chuyển một ý:**

> **Plan:** `store.add({userId}, text, agent)` dùng `updateOne` với điều kiện `facts.49` không tồn tại và `key` chưa có, kèm upsert; trùng khóa thì đọc lại để phân biệt `duplicate`/`limit`.
>
> **Bản giải thích (mục 4 — "Hai tab cùng ghi nhớ một lúc"):** Bạn mở hai tab, hai agent cùng ghi nhớ cho bạn. Hệ thống kiểm tra "câu này chưa có" và "chưa đủ 50 ghi nhớ" ngay trong cùng một lần ghi, nên không bao giờ vượt 50 hay bị trùng. Ghi nhớ thứ 51 bị từ chối chứ không đè lên cái cũ.
