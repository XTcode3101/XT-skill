---
name: thuan-news
description: Tìm kiếm, chọn lọc và tổng hợp các tin tức công nghệ IT & AI nóng hổi nhất từ các nguồn uy tín quốc tế và Việt Nam, viết thành bản tin tiếng Việt lưu vào file news-yy-mm-dd.md kèm link bài báo gốc. Dùng khi người dùng gọi "thuan-news", yêu cầu đọc báo công nghệ, điểm tin IT/AI hôm nay, tuần này hoặc tháng này.
---

# Thuan News — Tổng hợp Bản tin Công nghệ IT & AI (`news-yy-mm-dd.md`)

Tìm kiếm các tin tức công nghệ (IT & AI) mới và đáng chú ý nhất, chọn lọc kỹ lưỡng rồi biên tập thành một bản tin tiếng Việt mạch lạc, đọc như bài báo hoàn chỉnh và lưu vào `news-yy-mm-dd.md` (với `yy-mm-dd` là ngày tổng hợp tin, ví dụ `news-26-11-23.md`).

## Quy mô & Phạm vi mặc định

- **Mặc định (điểm tin ngày / không nói rõ thời gian):** Chỉ chọn **2–3 tin thực sự nóng hổi, có sức ảnh hưởng lớn nhất** trong 24–48 giờ gần nhất. Tuyệt đối không nhồi nhét tin lặt vặt.
- **Tổng hợp tuần hoặc tháng (khi người dùng yêu cầu rõ):** Chọn **5–10 tin hot nhất** trong khoảng thời gian đó (7 ngày hoặc 30 ngày gần nhất), ưu tiên các sự kiện tạo bước ngoặt hoặc xu hướng lớn.
- **Lĩnh vực trọng tâm:** AI (mô hình mới, open-source, agent, hạ tầng GPU/chip, chính sách AI) và IT (cloud, bảo mật, công cụ lập trình, Big Tech, thị trường công nghệ Việt Nam).

## Nguồn tin ưu tiên

Tìm kiếm và đối chiếu từ các nguồn uy tín sau (ưu tiên bài gốc, loại bỏ tin rác, clickbait, bài PR thuần túy hoặc tin cũ xào lại):

### 1. Quốc tế (Global)
- **Lab & AI Core:** OpenAI News, Google DeepMind Blog, Anthropic News, Hugging Face Blog.
- **Kỹ thuật & Hạ tầng:** Ars Technica, The Register, Hacker News (Y Combinator).
- **Phân tích & Tin nhanh:** MIT Technology Review, IEEE Spectrum, Wired, TechCrunch, The Verge.

### 2. Việt Nam
- **Báo chí & Tin công nghệ:** VnExpress (Số hóa), GenK, Znews (Công nghệ).
- **Kinh tế số & Doanh nghiệp Tech:** CafeBiz / CafeF (mục Công nghệ / Kinh tế số).
- **Chuyên sâu AI trong nước:** AI Việt Nam (`aivietnam.vn`), AI Insight.

## Quy trình thực hiện (Steps)

### Bước 1: Xác định khung thời gian & số lượng tin
1. Xác định ngày hiện tại theo format `yy-mm-dd` để đặt tên file `news-yy-mm-dd.md` (lưu tại thư mục làm việc hiện tại trừ khi người dùng chỉ định nơi khác).
2. Xác định chế độ tổng hợp:
   - **Ngày (mặc định):** 2–3 tin nóng nhất trong 1–2 ngày qua.
   - **Tuần / Tháng:** 5–10 tin hot nhất trong tuần / tháng qua.
   - Nếu người dùng có yêu cầu thêm (ví dụ: chỉ tin AI, chỉ tin Việt Nam, chỉ open-source), thu hẹp phạm vi tìm kiếm tương ứng.

### Bước 2: Tìm kiếm & Chọn lọc tin nóng
1. Tìm kiếm song song tin mới nhất từ các nguồn Global và Việt Nam trong khung thời gian đã chốt.
2. Chấm điểm độ "nóng" dựa trên mức độ tác động thực tế:
   - Ra mắt mô hình/công cụ AI hoặc sản phẩm công nghệ tạo thay đổi lớn.
   - Đột phá nghiên cứu / open-source được cộng đồng kỹ sư bàn luận nhiều.
   - Thương vụ đầu tư, M&A, biến động nhân sự cấp cao hoặc chính sách/luật AI quan trọng.
   - Sự cố hạ tầng, lỗ hổng bảo mật lớn hoặc chuyển động đáng chú ý của doanh nghiệp công nghệ tại Việt Nam.
3. Mở đọc hoặc kiểm tra kỹ nội dung và **URL gốc** của từng bài báo được chọn; đảm bảo ngày đăng nằm đúng trong khung thời gian và không bị trùng lặp chủ đề.

### Bước 3: Biên tập bản tin (`news-yy-mm-dd.md`)
Viết bằng **tiếng Việt** tự nhiên, súc tích, văn phong báo chí công nghệ chuyên nghiệp (giữ nguyên thuật ngữ IT/AI tiếng Anh quen thuộc như `LLM`, `Agent`, `Open-source`, `Benchmark`, `API`, `Cloud`...). Mỗi tin trình bày như một bài tin tức ngắn hoàn chỉnh gồm:
- **Tiêu đề bài báo:** Rõ ràng, nêu bật thông tin chính, không giật gân sai sự thật.
- **Sapo (Mở đầu):** 1–2 câu tóm tắt nhanh ai làm gì, khi nào, ở đâu.
- **Nội dung chính:** 1–2 đoạn văn kể lại diễn biến, tính năng nổi bật, số liệu hoặc bối cảnh cụ thể.
- **Góc nhìn / Tác động:** 1 đoạn ngắn giải thích vì sao tin này đáng chú ý đối với người làm IT/AI (ảnh hưởng tới developer, doanh nghiệp hay xu hướng ngành).
- **Link bài viết gốc:** Ghi rõ tên trang báo, ngày đăng và link trực tiếp.

### Bước 4: Lưu file & Phản hồi
1. Ghi toàn bộ bản tin vào `news-yy-mm-dd.md`.
2. Thông báo cho người dùng đường dẫn file vừa tạo và tóm tắt nhanh danh sách các tiêu đề tin có trong bản tin.

## Định dạng chuẩn của `news-yy-mm-dd.md`

```markdown
# Bản tin Công nghệ & AI — <DD/MM/YYYY> *(hoặc Tuần/Tháng ...)*

> **Phạm vi:** <Tin nóng 24h qua / Top tin nổi bật tuần ... / tháng ...> | **Số lượng:** <X> tin chọn lọc

---

## 1. <Tiêu đề tin tức súc tích, hấp dẫn>

**<1–2 câu sapo tóm tắt cốt lõi sự kiện: ai, làm gì, khi nào.>**

<1–2 đoạn văn trình bày chi tiết diễn biến, các thông số/tính năng đáng chú ý hoặc bối cảnh sự kiện.>

**Tác động đáng chú ý:** <1 đoạn ngắn phân tích ý nghĩa thực tế đối với giới IT/AI, developer hoặc thị trường.>

- **Nguồn:** [<Tên trang báo>](<URL bài viết gốc>) *(Ngày đăng: DD/MM/YYYY)*

---

## 2. <Tiêu đề tin thứ 2>
...
```
