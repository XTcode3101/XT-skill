---
name: xt-news
description: 'Dùng khi người dùng gọi "xt-news", muốn đọc tin công nghệ, hỏi "hôm nay có tin IT/AI gì", "điểm tin tuần này / tháng này", hoặc cần file news-yy-mm-dd.md.'
---

# XT News — Tổng hợp Bản tin Công nghệ IT & AI (`news-yy-mm-dd.md`)

Tìm kiếm các tin tức công nghệ (IT & AI) mới và đáng chú ý nhất, chọn lọc kỹ lưỡng rồi biên tập thành một bản tin tiếng Việt mạch lạc, đọc như bài báo hoàn chỉnh và lưu vào `news-yy-mm-dd.md` (với `yy-mm-dd` là ngày tổng hợp tin, ví dụ `news-26-11-23.md`).

## Quy mô & Phạm vi mặc định

- **Mặc định (điểm tin ngày / không nói rõ thời gian):** Chỉ chọn **2–3 tin thực sự nóng hổi, có sức ảnh hưởng lớn nhất** trong 24–48 giờ gần nhất. Tuyệt đối không nhồi nhét tin lặt vặt.
- **Tổng hợp tuần hoặc tháng (khi người dùng yêu cầu rõ):** Chọn **5–10 tin hot nhất** trong khoảng thời gian đó (7 ngày hoặc 30 ngày gần nhất), ưu tiên các sự kiện tạo bước ngoặt hoặc xu hướng lớn.
- **Lĩnh vực trọng tâm:**
  - **Tin tức sản phẩm & thị trường:** Mô hình AI mới, Big Tech, hạ tầng GPU/chip, cloud, bảo mật, chính sách AI, thị trường công nghệ Việt Nam.
  - **Tin tức kỹ thuật & nghiên cứu (Engineering / Deep Tech):** Repo GitHub AI/IT đang hot (trending, công cụ cho dev, agent framework, thư viện local LLM/inference), kỹ thuật & kiến trúc AI mới (tối ưu hóa, RAG, Agent pattern, hệ thống phân tán), bài báo nghiên cứu (paper) nổi bật và bài chia sẻ kỹ thuật chuyên sâu (engineering blog).

## Nguồn tin ưu tiên

Tìm kiếm và đối chiếu từ các nguồn uy tín sau (ưu tiên bài gốc, repo gốc, paper gốc; loại bỏ tin rác, clickbait, bài PR thuần túy hoặc tin cũ xào lại):

### 1. Quốc tế (Global)
- **Lab & AI Core:** OpenAI News/Research, Google DeepMind Blog/Research, Anthropic News/Research, Meta AI (FAIR), Microsoft Research, Hugging Face Blog.
- **Nghiên cứu & Paper AI:** arXiv (`cs.CL`, `cs.LG`, `cs.AI`, `cs.CV`), Hugging Face Daily Papers, Papers with Code, alphaXiv, The Batch (DeepLearning.AI).
- **Kỹ thuật, Engineering Blog & Repo GitHub:** GitHub Trending (AI/ML/DevTools), GitHub Blog, Hacker News (Y Combinator), Lobste.rs, engineering blog của các đội ngũ hạ tầng lớn (Cloudflare Blog, Netflix TechBlog, Uber Engineering, Tailscale Blog, Fly.io) và các chuyên gia đầu ngành (Simon Willison, Lilian Weng, Chip Huyen, Eugene Yan, Sebastian Raschka / *Ahead of AI*).
- **Hạ tầng, Phân tích & Tin nhanh:** Ars Technica, The Register, MIT Technology Review, IEEE Spectrum, Wired, TechCrunch, The Verge.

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
1. Tìm kiếm song song tin mới nhất từ các nguồn Global, cộng đồng kỹ thuật (GitHub, arXiv/HF Papers, Hacker News) và Việt Nam trong khung thời gian đã chốt.
2. **Cân bằng nội dung:** Không để bản tin chỉ toàn tin ra mắt sản phẩm thương mại hay biến động thị trường. Cần phối hợp hài hòa giữa **tin tức sản phẩm/thị trường** và **tin tức kỹ thuật/nghiên cứu** (repo GitHub hot, kỹ thuật AI mới, paper đáng chú ý), đặc biệt với bản tin tuần/tháng nên có ít nhất 2–3 mục thuần kỹ thuật/repo/paper.
3. Chấm điểm độ "nóng" dựa trên mức độ tác động thực tế:
   - Ra mắt mô hình/công cụ AI hoặc sản phẩm công nghệ tạo thay đổi lớn.
   - **Repo GitHub AI/IT đang viral hoặc đạt cột mốc chú ý:** thư viện, CLI, agent framework, công cụ local LLM/inference được cộng đồng dev bàn luận nhiều.
   - **Kỹ thuật & bài báo nghiên cứu (Paper / Engineering Blog):** phương pháp mới giúp tối ưu hiệu năng, giảm chi phí, cải thiện độ chính xác hoặc giải quyết bài toán kỹ thuật thực tế.
   - Thương vụ đầu tư, M&A, biến động nhân sự cấp cao hoặc chính sách/luật AI quan trọng.
   - Sự cố hạ tầng, lỗ hổng bảo mật lớn hoặc chuyển động đáng chú ý của doanh nghiệp công nghệ tại Việt Nam.
4. Mở đọc hoặc kiểm tra kỹ nội dung và **URL gốc** (bài báo, repo GitHub, hoặc link arXiv/paper) của từng mục được chọn; đảm bảo ngày đăng nằm đúng trong khung thời gian và không bị trùng lặp chủ đề.

### Bước 3: Biên tập bản tin (`news-yy-mm-dd.md`)
Viết bằng **tiếng Việt** tự nhiên, súc tích, văn phong báo chí công nghệ chuyên nghiệp (giữ nguyên thuật ngữ IT/AI tiếng Anh quen thuộc như `LLM`, `Agent`, `Open-source`, `Benchmark`, `API`, `Cloud`...). Mỗi tin trình bày như một bài tin tức ngắn hoàn chỉnh gồm:
- **Tiêu đề bài báo:** Rõ ràng, nêu bật thông tin chính, không giật gân sai sự thật.
- **Sapo (Mở đầu):** 1–2 câu tóm tắt nhanh ai làm gì, khi nào, ở đâu (hoặc repo/paper này giải quyết vấn đề gì).
- **Nội dung chính:** 1–2 đoạn văn kể lại diễn biến, tính năng nổi bật, số liệu hoặc bối cảnh cụ thể. *(Với tin repo GitHub, kỹ thuật mới hoặc paper: cần nêu rõ cơ chế/ý tưởng kỹ thuật cốt lõi, điểm khác biệt so với cách làm cũ và benchmark/kết quả nổi bật nếu có).*
- **Góc nhìn / Tác động:** 1 đoạn ngắn giải thích vì sao tin này đáng chú ý đối với người làm IT/AI (ảnh hưởng tới developer, cách áp dụng vào code/hệ thống thực tế hay xu hướng ngành).
- **Link bài viết gốc:** Ghi rõ tên trang báo/nền tảng (GitHub, arXiv, blog...), ngày đăng và link trực tiếp.

### Bước 4: Lưu file & Phản hồi
1. Ghi toàn bộ bản tin vào `news-yy-mm-dd.md`.
2. Thông báo cho người dùng đường dẫn file vừa tạo và tóm tắt nhanh danh sách các tiêu đề tin có trong bản tin.

## Định dạng chuẩn của `news-yy-mm-dd.md`

Bản tin luôn được chia rõ làm **2 phần** (`News` và `Tech mới & Nghiên cứu mới`):

```markdown
# Bản tin Công nghệ & AI — <DD/MM/YYYY> *(hoặc Tuần/Tháng ...)*

> **Phạm vi:** <Tin nóng 24h qua / Top tin nổi bật tuần ... / tháng ...> | **Số lượng:** <X> tin chọn lọc (<A> News + <B> Tech & Nghiên cứu)

---

## Phần 1: Tin tức Công nghệ & Thị trường (News)

### 1. <Tiêu đề tin tức súc tích, hấp dẫn>

**<1–2 câu sapo tóm tắt cốt lõi sự kiện: ai, làm gì, khi nào.>**

<1–2 đoạn văn trình bày chi tiết diễn biến, các thông số/tính năng đáng chú ý hoặc bối cảnh sự kiện.>

**Tác động đáng chú ý:** <1 đoạn ngắn phân tích ý nghĩa thực tế đối với giới IT/AI, developer hoặc thị trường.>

- **Nguồn:** [<Tên trang báo>](<URL bài viết gốc>) *(Ngày đăng: DD/MM/YYYY)*

---

## Phần 2: Tech mới & Nghiên cứu mới (New Tech & Research)

### <A+1>. <Tiêu đề repo GitHub / kỹ thuật mới / paper nghiên cứu>

**<1–2 câu sapo tóm tắt repo/kỹ thuật/paper này giải quyết vấn đề gì, của ai.>**

<1–2 đoạn văn trình bày cơ chế kỹ thuật cốt lõi, điểm khác biệt so với cách làm cũ, và benchmark hoặc kết quả nổi bật.>

**Tác động đáng chú ý:** <1 đoạn ngắn phân tích cách developer có thể thử nghiệm hoặc áp dụng vào hệ thống thực tế.>

- **Nguồn:** [<GitHub / arXiv / Blog>](<URL gốc>) *(Ngày đăng: DD/MM/YYYY)*
```
