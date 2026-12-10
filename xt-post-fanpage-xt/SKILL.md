---
name: xt-post-fanpage-xt
description: Hướng dẫn dùng postfanpage.py để đăng bài (nội dung từ file txt kèm 0 hoặc nhiều ảnh) lên Facebook Fanpage XT, bắt buộc bật môi trường conda pywork trước khi chạy. Dùng khi người dùng gọi "xt-post-fanpage-xt", yêu cầu đăng bài lên fanpage / Facebook page, hoặc đăng nội dung kèm ảnh bằng postfanpage.py.
---

# XT Post Fanpage XT — Đăng bài lên Fanpage bằng `postfanpage.py`

Script: `C:\Users\thuan\OneDrive\Documents\code\sideproject\newsAI\postfanpage.py`

Script đọc nội dung bài từ file `.txt`, upload các ảnh (link hoặc file local) rồi đăng **một bài viết duy nhất** lên fanpage qua Facebook Graph API.

## Điều kiện bắt buộc

1. **Phải bật conda env `pywork`** trước khi chạy, nếu không script sẽ thiếu thư viện (`requests`) và không chạy được.
2. File `.env` nằm **cạnh** `postfanpage.py` (cùng thư mục `newsAI`) chứa:
   ```
   FB_PAGE_ID=<id fanpage>
   FB_PAGE_TOKEN=<page access token>
   # FB_API_VERSION=v27.0   (tuỳ chọn, mặc định v27.0)
   ```
   Token cần quyền `pages_manage_posts` và `pages_read_engagement`. Không bao giờ in token ra màn hình hay ghi thẳng vào code.

## Cách chạy

Chạy trong thư mục `newsAI`, **luôn kích hoạt môi trường trước**:

**PowerShell**
```powershell
conda activate pywork
python postfanpage.py <file.txt> [<ảnh1> <ảnh2> ...]
```

**Bash tool hoặc khi `conda activate` không khả dụng** — gọi thẳng python của env `pywork` (KHÔNG dùng `conda run`: nó lỗi `UnicodeEncodeError` khi in tiếng Việt trên Windows và che mất kết quả đăng bài):
```bash
PYTHONUTF8=1 PYTHONIOENCODING=utf-8 "/c/Users/thuan/.conda/envs/pywork/python.exe" postfanpage.py <file.txt> [<ảnh1> <ảnh2> ...]
```
Trong PowerShell: `$env:PYTHONUTF8=1; & "C:\Users\thuan\.conda\envs\pywork\python.exe" postfanpage.py <file.txt> ...`

Ví dụ:
```powershell
# Đăng chữ + 2 ảnh từ link
python postfanpage.py test.txt https://example.com/1.jpg https://example.com/2.jpg

# Đăng chữ + 1 ảnh local (dùng nháy thường, xem lưu ý bên dưới)
python postfanpage.py test.txt "C:\Users\thuan\OneDrive\Pictures\Background\AI-mobile.png"

# Chỉ đăng chữ, không ảnh
python postfanpage.py test.txt
```

Tham số:

| Tham số | Bắt buộc | Ý nghĩa |
|---|---|---|
| `file.txt` | Có | File UTF-8 chứa nội dung bài; không được trống |
| `ảnh...` | Không | Link `http(s)://...` hoặc đường dẫn file ảnh local, số lượng tuỳ ý |

## Quy trình khi được yêu cầu đăng bài

1. Xác định nội dung: nếu người dùng đưa chữ trực tiếp, ghi vào file `.txt` UTF-8 trong thư mục làm việc rồi mới truyền cho script.
2. Xác nhận với người dùng nội dung và danh sách ảnh trước khi chạy, vì **đăng bài là công khai và khó thu hồi**. Chỉ bỏ qua bước này khi người dùng đã nói rõ cứ đăng luôn.
3. Chạy lệnh trong env `pywork` như trên.
4. Đọc kết quả: thành công in `Đăng thành công, post id: ...`; thất bại in `Lỗi Facebook: {...}` và dừng.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
|---|---|---|
| `ModuleNotFoundError: requests` | Chưa bật env `pywork` | `conda activate pywork` hoặc gọi thẳng `python.exe` của env `pywork` |
| `UnicodeEncodeError: 'charmap'` từ `conda run` (bài có thể ĐÃ đăng) | `conda run` in tiếng Việt bằng cp1252 | Không chạy lại ngay: kiểm tra feed fanpage trước để tránh đăng trùng; lần sau gọi python trực tiếp với `PYTHONUTF8=1` |
| `Thiếu FB_PAGE_ID hoặc FB_PAGE_TOKEN` | `.env` thiếu hoặc không nằm cạnh script | Tạo/sửa `.env` cạnh `postfanpage.py` |
| `OSError: Invalid argument: 'rC:\...'` | Gõ `r"C:\..."` trong PowerShell; tiền tố `r` là cú pháp Python | Bỏ chữ `r`, chỉ dùng `"C:\..."` |
| `Lỗi Facebook` kèm `OAuthException` / code 190 | Token hết hạn hoặc sai | Lấy lại Page Access Token |
| `Lỗi Facebook` kèm code 200 / 10 | Token thiếu quyền | Cấp `pages_manage_posts` |
| `File nội dung đang trống` | File txt rỗng | Ghi nội dung vào file |

## Ghi chú

- Mỗi ảnh được upload ở chế độ `published=false` rồi gắn vào bài qua `attached_media`, nên 1 hay nhiều ảnh đều chỉ ra một bài viết.
- Thêm `.env` vào `.gitignore` để token không bị đẩy lên repo.
