---
name: xt-readme-agents
description: 'Dùng khi người dùng gọi "xt-readme-agents", muốn viết hoặc cập nhật README.md và AGENTS.md cho một dự án code, nói "viết readme", "tạo agents.md", "hướng dẫn cài đặt và chạy", chuẩn bị đăng dự án lên GitHub, hoặc dự án đã có docs/explain-tên-dự-án-architecture-overview.md và bản -detail.md cần biến thành README cho người và AGENTS.md cho agent.'
---

# XT README + AGENTS — Cửa vào dự án cho người và cho agent

Người dùng chỉ một folder dự án (không chỉ thì lấy dự án hiện tại). Skill viết **hai file ở gốc dự án**:

| File | Người đọc | Vai trò |
|---|---|---|
| `README.md` | Người mới tới dự án | Dự án làm gì, kiến trúc + luồng chính, cài đặt và chạy. Đọc trong 5 phút |
| `AGENTS.md` | Agent sắp sửa code | Bản đồ dự án, quy tắc phải giữ, lệnh, và **cách đọc `explain-<tên-dự-án>-architecture-detail.md`** khi cần sâu hơn |

Skill cũng **dọn hai bản kiến trúc** cho sạch dấu vết quá trình phát triển, để cả repo sẵn sàng đăng công khai.

Nguồn chính là hai bản kiến trúc của `xt-explain-architecture`. Code chỉ để **kiểm** những gì sẽ ghi thành lệnh, phiên bản, cổng, biến cấu hình. Không đọc lại toàn bộ code.

## Bước 1: Tìm nguồn

- **Bản kiến trúc:** `docs/explain-<tên-dự-án>-architecture-overview.md` và `docs/explain-<tên-dự-án>-architecture-detail.md`. Tìm bằng mẫu `docs/explain-*-architecture-overview.md` và `docs/explain-*-architecture-detail.md`.
  - Có nhiều cặp: lấy cặp mang tên dự án đang làm; vẫn không rõ thì hỏi.
  - Chỉ có tên cũ (`explain-architecture-overview.md`, `explain-architecture-detail.md`): vẫn dùng được, đổi sang tên mới theo quy tắc của `xt-explain-architecture` và sửa mọi link trỏ tới chúng.
  - Không có cả hai: dừng, đề xuất chạy `xt-explain-architecture` trước. Người dùng vẫn muốn làm luôn thì đọc lướt code như bước 2 của skill đó và ghi trong câu trả lời là README dựng không có bản kiến trúc.
  - Chỉ có bản tổng quan: viết được README; AGENTS.md bỏ mục "Đọc sâu" và ghi là chưa có bản chi tiết.
- **Nguồn vận hành để kiểm:** `package.json` (scripts, `engines`, workspaces) hoặc file build tương ứng (`pyproject.toml`, `Makefile`, `Dockerfile`…), file mẫu cấu hình (`.env.example`), hướng dẫn chạy sẵn có (`docs/run.md`, `CONTRIBUTING.md`), entry point được bản chi tiết nhắc tới.
- `README.md` / `AGENTS.md` đã có: đọc trước. Cập nhật, giữ phần người dùng tự viết (giấy phép, badge, ghi chú riêng); chỉ thay phần do skill quản.
- Không đọc `.env`, khoá, token. Chỉ ghi là file đó tồn tại và lấy tên biến từ file mẫu.

## Bước 2: Kiểm sự thật trước khi viết

Bản kiến trúc có thể cũ hơn code. Mọi giá trị sẽ thành lệnh hoặc con số trong hai file phải khớp nguồn vận hành:

| Ghi gì | Kiểm ở đâu |
|---|---|
| Lệnh cài, test, chạy | `scripts` trong `package.json` (hoặc tương đương). Lệnh không có ở đó thì không ghi |
| Phiên bản runtime | `engines` / `.nvmrc` / `requires-python` của dự án, rồi `engines` của các dependency chính (trong `node_modules/<pkg>/package.json`). Lấy mức **thấp nhất thoả mọi nguồn** đã kiểm. Chỉ có docs nói thì ghi kèm "(theo `<file>`)". Không suy từ phiên bản máy đang dùng |
| Cổng, biến môi trường, giá trị mặc định | Grep chỗ code đọc biến (`process.env`, `os.environ`…) và file mẫu cấu hình. Biến code đọc mà file mẫu không có vẫn ghi. Mỗi biến ghi rõ **bắt buộc** hay **tuỳ chọn** theo code |
| Số test, số module | Đếm lại, hoặc bỏ con số |
| Cách triển khai lên máy khác (remote, server) | Chỉ ghi những gì docs vận hành đã nói. Không tự bịa quy trình deploy |
| Nguồn và dự án tham khảo | `name`, `license`, `repository` trong `package.json` (hoặc metadata tương đương) của các dependency chính; comment ghi "chép từ…" trong code; tài liệu của thư viện mà dự án dựa vào. Chỉ ghi điều đã thấy trong các nguồn này |

Các nguồn lệch nhau (bản kiến trúc, docs vận hành, code): ghi theo code, và báo chỗ lệch trong câu trả lời cuối (đề xuất cập nhật bản kiến trúc).

## Bước 3: Dọn hai bản kiến trúc

`xt-explain-architecture` viết cho người vừa nhờ agent code, nên còn dấu vết của quá trình đó. Sửa thẳng vào hai file, giữ nguyên nội dung kỹ thuật, chỉ đổi giọng và bỏ chi tiết riêng tư:

| Dấu vết | Sửa thành |
|---|---|
| Mục "Bạn đã yêu cầu gì", câu "lấy từ hội thoại", "bạn đổi yêu cầu…" | Tên mục "Yêu cầu và phạm vi" (giữ số mục); kể yêu cầu như mục tiêu của dự án |
| Giọng ngôi thứ nhất của agent ("Mình không chạy…", "mình thấy…") | Câu trung tính ("Quan sát khi đọc code, chưa chạy thử ngoài bộ test") |
| Chi tiết máy và mạng của người dùng: hệ điều hành máy dev (`Win10`), "proxy công ty", IP nội bộ, đường dẫn home, tên user | Từ chung: "máy chạy agent", "proxy HTTP", IP mẫu (`10.0.0.5`), `/home/user/...` |
| Nhắc tới quá trình làm: "từ review", "so với plan", "lần trước", tên nhánh, mã commit, ngày giờ phiên làm | Bỏ, hoặc nói thành sự thật về code hiện tại ("Ngoài thiết kế ban đầu, code còn có…") |
| Link tới file không còn trong repo (spec, plan, design, ghi chú) | Bỏ link, giữ tên tài liệu dạng chữ nếu câu cần |

Đổi tên mục nào thì nhớ tên mới để AGENTS.md trỏ đúng ở bước 5. Mục lục đầu bản chi tiết (link neo `#...`) phải sửa theo.

### Giấy phép (mặc định MIT)

- Chưa có `LICENSE` và người dùng không nói giấy phép khác: tạo `LICENSE` với nguyên văn MIT License, năm hiện tại, chủ bản quyền là `git config user.name` (báo tên đã dùng trong câu trả lời để người dùng đổi nếu muốn). Đã có `LICENSE` thì giữ nguyên.
- Thêm `"license": "MIT"` (hoặc giấy phép đang có) vào `package.json` gốc và các package con (hoặc `pyproject.toml`…), kèm `description` nếu thiếu. Không tự điền `repository` khi chưa biết URL.
- File chép từ dự án khác: dòng đầu ghi link nguồn trên GitHub và dòng bản quyền + giấy phép gốc (lấy từ file `LICENSE` của dự án đó). Đường dẫn trên máy local không thay được link.
- Chưa có `.gitattributes`: tạo với `* text=auto eol=lf` rồi `git add --renormalize .` nếu là repo git.

## Bước 4: Viết `README.md`

Viết cho người chưa biết gì về dự án. Thuật ngữ xuất hiện lần đầu thì giải thích ngay bằng một cụm ngắn. Không có `file:line`.

```markdown
# <Tên dự án>

<1–2 câu: dự án làm gì, cho ai.>

> Dự án có sẵn [AGENTS.md](AGENTS.md): mở dự án bằng coding agent của bạn (Claude Code, Codex, Cursor…) rồi hỏi, agent sẽ đọc file này để hiểu dự án và biết tìm chi tiết ở đâu.

## Dự án để làm gì
<3–5 câu lời thường: vấn đề, ai dùng, nằm ở đâu trong hệ thống lớn hơn, điểm khác biệt.>

## Kiến trúc chính
<Sơ đồ mermaid flowchart các module (≤ 8 khối), lấy từ bản tổng quan. Dự án có giao diện thì giao diện và phần xử lý phía sau (server, agent, API) là hai khối riêng.>
<Bảng | Module/Package | Làm gì | — mỗi dòng 1 câu.>

## Luồng hoạt động chính
<2–4 luồng quan trọng nhất của bản tổng quan, mỗi luồng 2–4 câu kiểu "bạn làm A → hệ thống làm B → bạn thấy C". Tối đa 1 sequenceDiagram.>

## Cài đặt và chạy
### Yêu cầu
<runtime + phiên bản, dịch vụ ngoài cần có (model API, máy remote, DB…).>
### Cài đặt
<lệnh đã kiểm ở bước 2.>
### Cấu hình
<các biến lấy từ file mẫu, mỗi biến 1 dòng: để làm gì. Không ghi giá trị bí mật.>
### Chạy
<mỗi cách chạy (server, client, web, CLI…) một khối lệnh + kết quả mong đợi khi chạy đúng.>
### Kiểm thử
<lệnh test, cần gì để test chạy.>
### Lỗi hay gặp
<bảng ngắn | Hiện tượng | Nguyên nhân | Cách xử lý |, tối đa 5 dòng; trỏ tới tài liệu vận hành nếu có.>

## Nguồn và dự án tham khảo
<dự án/thư viện mà dự án này xây trên: tên + link repo + giấy phép + phiên bản ghim, mỗi cái 1 dòng nói dùng vào việc gì. Thêm file chép từ dự án khác và ý tưởng/ví dụ đã dựa vào. Lấy từ nguồn đã kiểm ở bước 2.>

## Giấy phép
<[MIT](LICENSE) hoặc giấy phép đang dùng; 1 câu về mã chép từ dự án khác và giấy phép của nó nếu có.>

## Tài liệu thêm
<link tới bản tổng quan, bản chi tiết, AGENTS.md, docs vận hành/thiết kế còn trong repo.>
```

## Bước 5: Viết `AGENTS.md`

Viết cho agent: dày thông tin, ít lời dẫn, được dùng tên hàm, tên file. **Không có số dòng ở bất kỳ đâu trong AGENTS.md** (kể cả khi trích từ bản chi tiết): ghi tên file + tên hàm. Dài khoảng 80–120 dòng. **AGENTS.md là bản đồ và luật, không phải bản sao của bản chi tiết.** Thứ gì đã có trong bản chi tiết thì trỏ tới mục của nó; chỉ chép vào AGENTS.md những gì agent cần ở **mọi** lượt làm việc.

```markdown
# AGENTS.md: <Tên dự án>

<1 câu: dự án là gì. 1 câu: người đọc README.md là người, file này cho agent.>

## 1. Bản đồ dự án
<Bảng | Folder/Package | Làm gì | Điểm vào chính | — điểm vào ghi tên hàm/file, không ghi số dòng.>
<Phụ thuộc ngoài quan trọng + phiên bản ghim, 1–2 dòng.>

## 2. Quy tắc phải giữ khi sửa code
<4–8 quy tắc rút từ "Tư duy thiết kế" và "Các logic chính" của bản chi tiết. Mỗi quy tắc 1–2 câu: phải làm gì / không được làm gì, kèm tên mục nguồn (vd "xem detail §5.9").>

## 3. Lệnh
<khối lệnh: cài, test, typecheck/lint, chạy từng phần. Đúng như đã kiểm ở bước 2.>
<biến cấu hình: tên biến, ai đọc nó. Ghi rõ không đọc/commit file bí mật.>

## 4. Luồng chính
<mỗi luồng 1 dòng: chuỗi module/hàm nó đi qua, dạng A → B → C.>

## 5. Đọc sâu: explain-<tên-dự-án>-architecture-detail.md
<Xem khung ở dưới.>

## 6. Sau khi sửa code
<chạy test nào; hành vi đổi thì cập nhật mục nào của bản chi tiết (hoặc chạy lại xt-explain-architecture) rồi chạy lại xt-readme-agents.>
```

### Khung mục "Đọc sâu"

Bản chi tiết dài, đọc cả file là phí context. Mục này dạy agent đọc theo việc:

1. **Câu mở:** đừng đọc cả file; tìm mục bằng mục lục đầu file hoặc grep tiêu đề (`^## `, `^### `), rồi đọc đúng mục đó (Read có `offset`/`limit`).
2. **Bảng "Cần làm → Đọc mục nào"** (8–12 dòng): mỗi dòng là một loại việc thực tế của dự án này (sửa luồng X, thêm module Y, đụng tới auth, sửa lỗi Z…) → số mục kèm tên mục, chép đúng chữ của tiêu đề (`§4.2 "Chatbot kết nối tới remote"`). **Trỏ bằng tên mục, không bằng số dòng**: số dòng đổi mỗi lần bản chi tiết được cập nhật, tên mục thì không.
3. **Thứ tự đọc cho một thay đổi:** §7 (file nào) → mở code → mục luồng §4.x (các nhánh lỗi) → §5.x (quy tắc liên quan) → §6 (lỗi đã biết, để không "sửa" nhầm hành vi có chủ đích).
4. **Quy ước đường dẫn** của bản chi tiết (nếu nó viết tắt như `server/` = `packages/…/src/`), chép 1 dòng.
5. **`file:line` trong bản chi tiết có thể đã lệch:** mở code xác nhận trước khi dựa vào.

## Bước 6: Tự kiểm tra

- Grep lại hai bản kiến trúc, README, AGENTS.md: không còn dấu vết ở bảng bước 3 (thử các từ `hội thoại`, `Mình`, `review`, `plan`, tên hệ điều hành máy dev, IP không phải IP mẫu).
- Mọi lệnh trong hai file có trong `scripts` (hoặc tương đương) hoặc là lệnh hệ thống chuẩn.
- Không có số dòng trong AGENTS.md; mọi tham chiếu tới bản chi tiết có số mục và tên mục khớp đúng một tiêu đề có thật (so với kết quả grep `^#` của bản chi tiết).
- README không có `file:line`; thuật ngữ đầu tiên đều có lời giải thích.
- Mọi link tương đối trong hai file trỏ tới file có thật trong repo.
- Mục "Nguồn và dự án tham khảo": mỗi link repo và giấy phép khớp metadata của gói.
- Không có giá trị bí mật; không có thông tin chỉ đúng trên máy người dùng (IP riêng, đường dẫn home) trừ khi là ví dụ ghi rõ là ví dụ.

## Bước 7: Trả lời người dùng

Ngắn: link hai file, những gì đã dọn trong hai bản kiến trúc, các chỗ bản kiến trúc lệch code (nếu có). Kèm phần giấy phép đã làm (tạo `LICENSE` MIT với chủ bản quyền nào, file nào được thêm dòng bản quyền gốc). Rồi báo **những thứ còn thiếu trước khi đăng** mà skill không tự làm:
- `repository` trong `package.json` (chưa biết URL);
- ảnh chụp giao diện (nếu dự án có giao diện);
- file chép từ dự án khác mà không tìm được giấy phép gốc.

## Cách viết

- Tiếng Việt (trừ khi người dùng yêu cầu khác), giữ nguyên tên API, lệnh, đường dẫn. Câu ngắn, mỗi câu một ý.
- README: gọi người đọc là "bạn", ưu tiên dễ hiểu hơn đầy đủ.
- AGENTS.md: mệnh lệnh ngắn, bảng và danh sách, không kể chuyện.
