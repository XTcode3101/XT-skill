# XT Skill

Bộ skill cá nhân cho coding agent (Claude Code, Codex, Antigravity, Pi…) mà mình dùng hằng ngày để học công nghệ mới, ghi chú, viết blog, và hiểu code do agent viết.

## Vì sao lại là skill?

Giờ ai cũng dùng coding agent, và phần lớn dùng cùng vài model giống nhau. Vậy điều gì khiến agent của người này làm việc tốt hơn agent của người khác?

Theo mình, một trong những thứ quan trọng nhất là **skill**: những bản hướng dẫn ngắn dạy agent làm một việc cụ thể *theo đúng cách bạn muốn*. Skill giúp agent:

- **Thông minh hơn.** Agent biết quy trình tốt nhất cho từng việc: tìm tài liệu từ nguồn nào trước, kiểm chứng ra sao, đọc code theo thứ tự nào. Nó không phải đoán.
- **Hợp với bạn hơn.** Agent viết đúng văn phong, đúng bố cục, đúng chỗ lưu file bạn quen dùng. Bạn không phải dặn đi dặn lại mỗi lần.

Repo này là những skill mình thấy thực sự hữu dụng. Bạn có thể **dùng luôn**, hoặc **đọc để tham khảo** rồi tự viết skill cho riêng mình. Mỗi skill chỉ là một file `SKILL.md`, đọc vài phút là hiểu.

## Danh sách skill

### Học một công nghệ mới

| Skill | Làm gì |
|---|---|
| [`xt-research`](xt-research/SKILL.md) | Tìm và chấm điểm tài liệu về một chủ đề: docs chính thống trước, rồi GitHub, rồi blog uy tín. Kết quả lưu vào `resource.md`. |
| [`xt-report`](xt-report/SKILL.md) | Đọc các nguồn trong `resource.md`, link hoặc repo GitHub, rồi viết `report.md` tổng quan ngắn (đọc 10–15 phút) để nắm mindset, kèm 2–3 tài liệu uy tín nên đọc tiếp để đi vào chi tiết. |
| [`xt-agent-teach`](xt-agent-teach/SKILL.md) | Tạo `AGENTS.md` để agent thành trợ giảng. Khi bạn hỏi, nó tra `report.md` trước, rồi tới 2–3 tài liệu "Đọc tiếp", rồi `resource.md` hoặc mã nguồn, vẫn thiếu thì tìm mới. |

### Ghi chú và tài liệu

| Skill | Làm gì |
|---|---|
| [`xt-standard-note`](xt-standard-note/SKILL.md) | Sửa thẳng vào note học tập, note nhiệm vụ hoặc note họp: làm rõ ý, sửa lỗi, sắp lại cho mạch lạc. Không thêm ý của AI. |
| [`xt-create-docs-from-note`](xt-create-docs-from-note/SKILL.md) | Biến note học tập thành 2 bản tài liệu song ngữ Việt và Anh, theo bố cục Tổng quan → Thành phần → Cách dùng. |
| [`xt-blog`](xt-blog/SKILL.md) | Biến `report.md` hoặc note thành bài blog công nghệ có dẫn dắt, giữ nguyên hình ảnh và sơ đồ. |
| [`xt-news`](xt-news/SKILL.md) | Tổng hợp tin IT và AI nổi bật trong ngày, tuần hoặc tháng từ nguồn trong nước và quốc tế, kèm link gốc. |

### Hiểu code do agent viết

Spec, plan và code của agent viết cho máy đọc, người đọc rất mệt. Hai skill đầu viết lại cho người: nhắc ngắn bạn đã yêu cầu gì, rồi tập trung vào **những gì agent tự quyết**.

| Skill | Làm gì |
|---|---|
| [`xt-explain-plan`](xt-explain-plan/SKILL.md) | **Trước khi code.** Gộp spec và plan thành `explain-<tên-dự-án>-plan.md` ngắn, dễ hiểu: hệ thống làm gì, tư duy thiết kế, các module, các luồng nghiệp vụ, các logic chính (xung đột, auth, lỗi…), chỗ agent làm khác yêu cầu. |
| [`xt-explain-architecture`](xt-explain-architecture/SKILL.md) | **Sau khi code.** Đưa một folder, skill đọc code và tài liệu rồi viết 2 bản `explain-<tên-dự-án>-architecture-overview.md` và `-detail.md`. **Tổng quan:** hệ thống làm gì, các module, các luồng chính. **Chi tiết:** thêm tư duy thiết kế, logic chính, nhiệm vụ từng file và folder. |
| [`xt-readme-agents`](xt-readme-agents/SKILL.md) | **Trước khi đăng dự án.** Từ 2 bản kiến trúc, viết `README.md` cho người (dự án làm gì, kiến trúc + luồng chính, cài đặt và chạy, nguồn tham khảo) và `AGENTS.md` cho coding agent (bản đồ dự án, quy tắc phải giữ, lệnh, cách đọc bản chi tiết theo từng việc). Lệnh, phiên bản, biến cấu hình đều được kiểm lại với code. Đồng thời dọn 2 bản kiến trúc cho sạch dấu vết lúc làm với agent (hội thoại, máy cá nhân, plan/review) , thêm giấy phép MIT mặc định (LICENSE, trường license, dòng bản quyền cho code chép) và báo những thứ còn thiếu trước khi đăng. |

## Các skill nối với nhau thế nào

```mermaid
flowchart LR
  A[xt-research] -->|resource.md| B[xt-report]
  B -->|report.md| C[xt-agent-teach]
  B -->|report.md| D[xt-blog]
  N[NOTE.md] --> S[xt-standard-note]
  S --> E[xt-create-docs-from-note]
  S --> D
  P[spec + plan] --> X[xt-explain-plan]
  X -.->|agent code xong| Y[xt-explain-architecture]
  Y -->|2 bản kiến trúc| R[xt-readme-agents]
```

Ví dụ khi học một thư viện mới:
1. `xt-research LangGraph` để gom tài liệu tốt nhất.
2. `xt-report` để nắm mindset trong 10–15 phút và biết nên đọc tiếp 2–3 tài liệu nào.
3. `xt-agent-teach` để vừa học vừa hỏi agent.
4. `xt-blog` khi muốn chia sẻ lại những gì đã học.

## Cài đặt

Clone repo:

```bash
git clone https://github.com/XTcode3101/XT-skill.git
```

Rồi copy các thư mục `xt-*` vào thư mục skill của agent bạn dùng:

| Agent | Thư mục skill |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex CLI | `~/.codex/skills/` |
| Antigravity | `~/.gemini/config/skills/` |
| Pi | `~/.pi/agent/skills/` |

```bash
# Ví dụ với Claude Code
cp -r XT-skill/xt-* ~/.claude/skills/
```

Chỉ cần skill nào thì copy thư mục skill đó.

## Cách dùng

Gọi tên skill trong lúc chat với agent, ví dụ:

```
/xt-research Model Context Protocol
xt-standard-note NOTE.md
xt-explain-plan docs/superpowers/plans/2026-12-10-feature.md
xt-explain-architecture D:/my-project
xt-readme-agents D:/my-project
```

Agent cũng tự dùng skill khi yêu cầu của bạn khớp với mô tả, ví dụ khi bạn nói "plan dài quá đọc không hiểu" hoặc "chuẩn hóa note này giúp mình".

## Tự viết skill cho mình

Một skill tối thiểu chỉ là một thư mục chứa file `SKILL.md`:

```markdown
---
name: ten-skill
description: Dùng khi người dùng ... (mô tả KHI NÀO cần dùng, agent dựa vào đây để chọn skill)
---

# Tên skill

Quy trình từng bước, khung output, ví dụ.
```

Vài kinh nghiệm khi viết:
- **`description` là thứ quan trọng nhất.** Agent chỉ đọc dòng này để quyết định có dùng skill hay không. Hãy ghi rõ các câu người dùng hay nói.
- **Mô tả output là gì** (các phần, theo thứ tự) hiệu quả hơn liệt kê "đừng làm X".
- **Cho agent chạy thử trước khi viết skill**, xem nó tự làm sai ở đâu, rồi viết skill để sửa đúng chỗ đó.
- Bắt đầu từ việc bạn làm lặp đi lặp lại và đã phải dặn agent quá 3 lần.

Các skill trong repo viết bằng tiếng Việt và theo thói quen làm việc của mình. Cứ thoải mái fork rồi sửa cho hợp với bạn.
