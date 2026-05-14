# TIGU Desktop

TIGU Desktop là công cụ desktop hỗ trợ tải video, xử lý phụ đề, dịch phụ đề, lồng tiếng và xuất video hoàn chỉnh. Tool phù hợp cho các workflow làm video ngắn, reup có biên tập, dịch phim/video, tạo voice dub và chuẩn bị file để chỉnh sửa tiếp trên CapCut hoặc Premiere.

## Chức năng chính

### 1. Tải video

TIGU Desktop hỗ trợ tải video từ nhiều nguồn khác nhau:

- Tải nhanh 1 video bằng URL.
- Tải danh sách video từ file Excel.
- Tải toàn bộ video từ 1 kênh.
- Sắp xếp video theo thứ tự mới nhất đến cũ nhất khi tải theo kênh.
- Gợi ý link mẫu theo từng nền tảng để hạn chế nhập sai URL.

Các nền tảng dự kiến/hỗ trợ:

- TikTok
- Douyin
- YouTube Shorts
- Instagram Reels / Instagram
- Rednote / Xiaohongshu
- BiliBili
- Youku
- Tencent Video
- Ixigua
- Vimeo
- Kwai
- Dailymotion
- ItemFix

### 2. Tách phụ đề từ video/audio

Tool hỗ trợ tạo phụ đề từ video hoặc audio theo nhiều cách:

- Tách phụ đề cứng bằng OCR.
- Chọn vùng OCR trực tiếp trên màn hình preview.
- Hỗ trợ nhiều vùng OCR cho video có phụ đề thay đổi vị trí.
- Tách phụ đề bằng AI speech-to-text từ video hoặc MP3.
- Xuất phụ đề dạng `.srt` có timestamp.
- Xuất nội dung dạng `.txt` để lấy toàn bộ kịch bản.
- Tự động chuẩn hóa video về FPS mặc định của tool để xử lý ổn định hơn.

### 3. Dịch phụ đề

TIGU Desktop hỗ trợ dịch phụ đề phục vụ lồng tiếng, reup và biên tập nội dung:

- Dịch phụ đề gốc sang nhiều ngôn ngữ.
- Hỗ trợ dịch tối đa 3 ngôn ngữ cùng lúc.
- Cho phép người dùng kết nối API dịch riêng.
- Hỗ trợ các mô hình/dịch vụ như ChatGPT, Gemini, DeepSeek, Grok, Claude, Google Translate, Bing Microsoft, Ollama và các LLM khác.
- Có cơ chế gộp nhiều đoạn phụ đề để lấy ngữ cảnh khi dịch.
- Có thể lấy thêm ngữ cảnh từ đoạn trước để bản dịch sát nghĩa hơn.
- Hỗ trợ chế độ dịch theo ý thay vì dịch từng chữ, phù hợp cho phim hoặc video có lời thoại.
- Hạn chế bản dịch dài quá mức so với phụ đề gốc để dễ khớp voice khi lồng tiếng.
- Hỗ trợ giữ nhất quán tên nhân vật, địa danh và thuật ngữ.

### 4. Sửa lỗi phụ đề

Tool hỗ trợ làm sạch và chỉnh sửa nội dung phụ đề:

- Kiểm tra chính tả và ngữ pháp bằng AI.
- Sửa lỗi phụ đề nhận diện sai từ YouTube, video tải về hoặc OCR.
- Cho phép xử lý cả file `.srt` và `.txt`.
- Cho phép người dùng dùng API AI riêng để sửa lỗi.
- Chỉnh sửa trực tiếp phụ đề gốc và phụ đề đã dịch trong bảng làm việc.

### 5. Kiểm tra độ dài bản dịch

TIGU Desktop có công cụ đối chiếu độ dài giữa phụ đề gốc và bản dịch:

- Hiển thị số ký tự/từ của phụ đề gốc.
- Hiển thị số ký tự/từ của bản dịch được chọn.
- Cảnh báo khi bản dịch dài hơn phụ đề gốc.
- Đánh dấu màu đỏ nếu bản dịch dài hơn.
- Đánh dấu màu xanh nếu bản dịch bằng hoặc ngắn hơn.
- Hỗ trợ kiểm tra từng ngôn ngữ dịch riêng biệt.

Chức năng này giúp voice dub dễ khớp thời lượng video gốc hơn.

### 6. Phân tích giọng nam/nữ

Tool hỗ trợ phân tích speaker để chuẩn bị lồng tiếng:

- Phân tích tự động giọng nam/nữ trong phụ đề hoặc audio.
- Cho phép chỉnh tay speaker nếu AI nhận diện chưa đúng.
- Gán giọng đọc riêng cho từng nhân vật hoặc từng nhóm thoại.
- Kết hợp trực tiếp với chức năng tạo voice dub.

### 7. Lồng tiếng và tạo voice dub

TIGU Desktop hỗ trợ tạo audio lồng tiếng từ phụ đề:

- Tạo voice từ phụ đề đã dịch.
- Hỗ trợ nhiều giọng đọc.
- Hỗ trợ gán giọng theo nhân vật/speaker.
- Tạo audio theo timestamp của phụ đề.
- Ghép voice vào video để tạo bản video đã lồng tiếng.
- Hỗ trợ các engine TTS như Edge TTS, OpenAI, Minimax hoặc local voice clone tùy cấu hình.

### 8. Voice clone

Tool có định hướng hỗ trợ clone giọng để tạo voice tự nhiên hơn:

- Quản lý giọng clone.
- Dùng giọng clone cho từng nhân vật hoặc từng nhóm subtitle.
- Kết hợp với workflow dịch phụ đề và lồng tiếng.
- Phục vụ làm video đa ngôn ngữ hoặc bản lồng tiếng theo phong cách riêng.

### 9. Render video

TIGU Desktop hỗ trợ render video sau khi đã tải, dịch và lồng tiếng:

- Ghép video với phụ đề.
- Ghép audio voice dub.
- Xuất video hoàn chỉnh.
- Lưu output trong thư mục dự án.
- Theo dõi tiến trình render trong app.
- Hỗ trợ xử lý bằng FFmpeg để đảm bảo chất lượng và tốc độ.

### 10. Xuất file chỉnh sửa

Tool hỗ trợ xuất tài nguyên để chỉnh sửa tiếp bằng phần mềm dựng video:

- Xuất video đã xử lý.
- Xuất file phụ đề `.srt`.
- Xuất audio voice dub.
- Xuất tài nguyên dự án để tiếp tục chỉnh trong CapCut hoặc Premiere.
- Định hướng hỗ trợ export project package gồm video, audio, subtitle và hiệu ứng nếu có.

### 11. Lưu preset

TIGU Desktop hỗ trợ lưu cấu hình để dùng lại:

- Lưu preset dịch phụ đề.
- Lưu preset giọng đọc.
- Lưu preset render.
- Lưu cấu hình API/model.
- Giúp xử lý nhiều video cùng một kiểu nhanh hơn.

### 12. Quản lý dự án và thư viện

Tool lưu dữ liệu theo dự án để dễ quản lý:

- Quản lý video tải về.
- Quản lý project xử lý video.
- Quản lý audio, phụ đề và file xuất.
- Quản lý thư viện tài nguyên dùng chung.
- Lưu cache để tăng tốc các lần xử lý sau.

## Quy trình sử dụng gợi ý

### Workflow tải và xử lý video

```text
Nhập URL hoặc file Excel
→ Tải video
→ Tách phụ đề
→ Dịch phụ đề
→ Kiểm tra độ dài bản dịch
→ Tạo voice dub
→ Render video
→ Xuất file hoàn chỉnh
```

### Workflow chỉ dịch phụ đề

```text
Import file SRT/TXT
→ Chọn ngôn ngữ dịch
→ Chọn model/API
→ Dịch phụ đề
→ Sửa lỗi và căn chỉnh
→ Export SRT/TXT
```

### Workflow lồng tiếng

```text
Import video hoặc phụ đề
→ Dịch phụ đề
→ Phân tích speaker
→ Gán giọng đọc
→ Tạo voice dub
→ Ghép audio vào video
→ Render output
```

## Nền tảng hỗ trợ

TIGU Desktop được đóng gói cho:

- macOS Apple Silicon
- macOS Intel
- Windows

## File release

### macOS

Các file release macOS thường gồm:

```text
TIGU-<version>-arm64.dmg
TIGU-<version>-arm64-mac.zip
TIGU-<version>.dmg
TIGU-<version>-mac.zip
latest-mac.yml
```

Ghi chú:

- File `.dmg` dùng để cài đặt lần đầu.
- File `.zip` dùng cho auto-update.
- `latest-mac.yml` là metadata để app kiểm tra phiên bản mới.

### Windows

Các file release Windows thường gồm:

```text
TIGU Setup <version>.exe
TIGU Setup <version>.exe.blockmap
latest.yml
```

Ghi chú:

- File `.exe` dùng để cài đặt app.
- File `.blockmap` dùng để hỗ trợ update.
- `latest.yml` là metadata để app kiểm tra phiên bản mới.

## Auto-update

TIGU Desktop hỗ trợ tự động kiểm tra và tải bản cập nhật mới.

- Server update: `https://tigu.io.vn/updates/`
- macOS dùng `latest-mac.yml`
- Windows dùng `latest.yml`
- Người dùng chỉ cần cài app lần đầu, các bản sau app có thể tự nhận update nếu file release đã được upload đúng.

## Dữ liệu người dùng

Dữ liệu xử lý được lưu cục bộ trên máy người dùng.

### macOS

```text
~/TIGU/
~/Library/Application Support/com.tigu.app/
```

### Windows

```text
C:\Users\<user>\TIGU\
C:\Users\<user>\AppData\Roaming\com.tigu.app\
```

## Ghi chú khi phát hành

- Tăng version trước khi build bản mới.
- Nếu có sửa backend Python hoặc thêm thư viện Python thì cần build lại backend.
- Nếu chỉ sửa giao diện hoặc Electron thì không cần build lại backend.
- macOS auto-update bắt buộc cần file `.zip`.
- Windows auto-update cần file `.exe`, `.blockmap` và `latest.yml`.
- Sau khi upload release, cần kiểm tra lại metadata trên update server.

## Debug cho người dùng

Nếu app gặp lỗi, có thể kiểm tra log tại:

- macOS: `~/tigu-debug.log`
- Windows: `C:\Users\<username>\tigu-debug.log`

DevTools trong app đã đóng gói:

- macOS: `Cmd + Shift + I`
- Windows: `Ctrl + Shift + I`
