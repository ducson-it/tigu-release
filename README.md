# TIGU Desktop

TIGU Desktop là ứng dụng desktop hỗ trợ tải video, tách phụ đề, dịch phụ đề, lồng tiếng, render video và xuất file hoàn chỉnh cho các workflow làm video ngắn, reup có biên tập, dịch phim/video và voice dub.

README này được viết lại theo hướng ngắn gọn, dễ cài và dễ bắt đầu sử dụng hơn, tham khảo cách tổ chức tài liệu của [ComfyUI](https://github.com/Comfy-Org/ComfyUI).

---

## Mục lục

- [Tổng quan](#tổng-quan)
- [Tính năng chính](#tính-năng-chính)
- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Chọn đúng cách cài theo nhu cầu](#chọn-đúng-cách-cài-theo-nhu-cầu)
- [Cài đặt](#cài-đặt)
  - [Bước 1. Kiểm tra máy bạn đang dùng GPU nào](#bước-1-kiểm-tra-máy-bạn-đang-dùng-gpu-nào)
  - [Bước 2. Cài driver GPU](#bước-2-cài-driver-gpu)
  - [Bước 3. Cài PyTorch CUDA nếu cần](#bước-3-cài-pytorch-cuda-nếu-cần)
  - [Bước 4. Cài TIGU Desktop](#bước-4-cài-tigu-desktop)
  - [Bước 5. Kiểm tra sau khi cài](#bước-5-kiểm-tra-sau-khi-cài)
- [Use cases phổ biến](#use-cases-phổ-biến)
- [Bắt đầu nhanh](#bắt-đầu-nhanh)
- [Workflow gợi ý](#workflow-gợi-ý)
- [Nền tảng hỗ trợ](#nền-tảng-hỗ-trợ)
- [File release](#file-release)
- [Auto-update](#auto-update)
- [Dữ liệu người dùng](#dữ-liệu-người-dùng)
- [Ghi chú khi phát hành](#ghi-chú-khi-phát-hành)
- [Debug](#debug)

---

## Tổng quan

TIGU Desktop phù hợp cho các nhu cầu:

- Tải video từ nhiều nền tảng.
- Tách phụ đề từ video/audio bằng OCR hoặc speech-to-text.
- Dịch phụ đề sang nhiều ngôn ngữ.
- Làm sạch và sửa lỗi subtitle.
- Gán speaker, tạo voice dub và ghép audio vào video.
- Render và xuất video hoàn chỉnh.
- Xuất tài nguyên để tiếp tục chỉnh sửa trong CapCut hoặc Premiere.

---

## Tính năng chính

### 1) Tải video

- Tải 1 video bằng URL.
- Tải danh sách video từ file Excel.
- Tải toàn bộ video từ 1 kênh.
- Sắp xếp video từ mới đến cũ khi tải theo kênh.
- Gợi ý link mẫu theo từng nền tảng để giảm nhập sai URL.

Các nền tảng dự kiến/hỗ trợ:

- TikTok
- Douyin
- YouTube Shorts
- Instagram / Reels
- Rednote / Xiaohongshu
- BiliBili
- Youku
- Tencent Video
- Ixigua
- Vimeo
- Kwai
- Dailymotion
- ItemFix

### 2) Tách phụ đề từ video/audio

- OCR subtitle cứng.
- Chọn vùng OCR trực tiếp trên preview.
- Hỗ trợ nhiều vùng OCR cho video có subtitle thay đổi vị trí.
- Speech-to-text từ video hoặc MP3.
- Xuất `.srt` có timestamp.
- Xuất `.txt` để lấy toàn bộ nội dung thoại/kịch bản.
- Tự chuẩn hóa FPS để xử lý ổn định hơn.

### 3) Dịch phụ đề

- Dịch subtitle gốc sang nhiều ngôn ngữ.
- Hỗ trợ dịch tối đa 3 ngôn ngữ cùng lúc.
- Cho phép dùng API dịch riêng.
- Hỗ trợ nhiều dịch vụ/model: ChatGPT, Gemini, DeepSeek, Grok, Claude, Google Translate, Bing Microsoft, Ollama và các LLM khác.
- Gộp nhiều đoạn subtitle để lấy ngữ cảnh trước khi dịch.
- Có thể lấy thêm ngữ cảnh từ đoạn trước.
- Hỗ trợ dịch theo ý/ngữ cảnh thay vì dịch từng chữ.
- Giới hạn độ dài bản dịch để dễ khớp voice khi lồng tiếng.
- Giữ nhất quán tên riêng, địa danh và thuật ngữ.

### 4) Sửa lỗi phụ đề

- Kiểm tra chính tả và ngữ pháp bằng AI.
- Sửa lỗi subtitle nhận diện sai từ YouTube, OCR hoặc video tải về.
- Hỗ trợ cả file `.srt` và `.txt`.
- Cho phép dùng API AI riêng để sửa lỗi.
- Chỉnh trực tiếp subtitle gốc và subtitle đã dịch trong bảng làm việc.

### 5) Kiểm tra độ dài bản dịch

- So sánh độ dài giữa subtitle gốc và bản dịch.
- Cảnh báo khi bản dịch dài hơn mức phù hợp.
- Đánh dấu màu để dễ rà soát.
- Kiểm tra riêng theo từng ngôn ngữ dịch.

Tính năng này đặc biệt hữu ích cho workflow voice dub.

### 6) Phân tích giọng nam/nữ / speaker

- Tự động phân tích speaker từ audio hoặc subtitle.
- Cho phép chỉnh tay khi AI nhận diện chưa đúng.
- Gán giọng đọc riêng theo nhân vật hoặc nhóm thoại.
- Kết hợp trực tiếp với bước tạo voice dub.

### 7) Lồng tiếng và tạo voice dub

- Tạo voice từ subtitle đã dịch.
- Hỗ trợ nhiều giọng đọc.
- Gán giọng theo nhân vật/speaker.
- Tạo audio bám theo timestamp subtitle.
- Ghép voice vào video.
- Hỗ trợ các engine như Edge TTS, OpenAI, Minimax hoặc local voice clone tùy cấu hình.

### 8) Voice clone

- Quản lý giọng clone.
- Dùng giọng clone cho từng nhân vật hoặc từng nhóm subtitle.
- Kết hợp với workflow dịch và lồng tiếng.
- Phù hợp cho video đa ngôn ngữ hoặc bản dub theo phong cách riêng.

### 9) Render video

- Ghép video với subtitle.
- Ghép audio voice dub.
- Xuất video hoàn chỉnh.
- Lưu output trong thư mục dự án.
- Theo dõi tiến trình render trong app.
- Hỗ trợ FFmpeg để đảm bảo chất lượng và tốc độ.

### 10) Xuất file chỉnh sửa

- Xuất video đã xử lý.
- Xuất `.srt`.
- Xuất audio voice dub.
- Xuất tài nguyên dự án để chỉnh tiếp trong CapCut hoặc Premiere.
- Có thể mở rộng sang export project package nếu workflow yêu cầu.

### 11) Lưu preset

- Lưu preset dịch phụ đề.
- Lưu preset giọng đọc.
- Lưu preset render.
- Lưu cấu hình API/model.
- Giúp xử lý hàng loạt nhanh hơn.

### 12) Quản lý dự án và thư viện

- Quản lý video tải về.
- Quản lý project xử lý video.
- Quản lý audio, subtitle và file xuất.
- Quản lý thư viện tài nguyên dùng chung.
- Lưu cache để tăng tốc các lần xử lý sau.

---

## Yêu cầu hệ thống

### Tối thiểu

- Windows 10/11 hoặc macOS.
- CPU 64-bit.
- RAM từ 8GB.
- Dung lượng trống đủ lớn cho video, cache, model và file render.

### Khuyến nghị

- RAM 16GB trở lên.
- GPU rời nếu dùng các tính năng AI, OCR, speech-to-text, voice clone hoặc render nặng.
- SSD để tăng tốc độ đọc/ghi.

### GPU hỗ trợ

- **NVIDIA**: khuyến nghị tốt nhất nếu bạn dùng workflow AI nặng.
- **Intel**: có thể dùng nếu máy có iGPU/dGPU Intel tương thích.
- **AMD**: tùy cấu hình và mức hỗ trợ của từng backend.

> Nếu bạn cần hiệu năng AI tốt và ít lỗi nhất, nên ưu tiên **NVIDIA + CUDA**.

---

## Chọn đúng cách cài theo nhu cầu

Trước khi cài, hãy xác định bạn thuộc nhóm nào:

### Trường hợp A - Chỉ dùng app cơ bản

Phù hợp nếu bạn chủ yếu:

- tải video,
- xử lý subtitle nhẹ,
- dùng API online để dịch/TTS,
- không chạy model AI local bằng GPU.

Bạn cần:

- cài TIGU Desktop,
- cập nhật driver GPU nếu muốn hệ thống ổn định hơn.

Bạn **không bắt buộc** phải cài PyTorch CUDA.

### Trường hợp B - Dùng AI local với NVIDIA

Phù hợp nếu bạn muốn:

- speech-to-text bằng GPU,
- chạy model local,
- voice clone local,
- tăng tốc xử lý bằng CUDA.

Bạn cần:

1. cài driver NVIDIA mới,
2. cài PyTorch CUDA,
3. cài TIGU Desktop.

### Trường hợp C - Laptop có Intel + NVIDIA

Phù hợp với đa số laptop gaming / creator.

Bạn cần:

1. kiểm tra máy có cả Intel và NVIDIA,
2. cài driver cho cả hai nếu cần,
3. ưu tiên GPU NVIDIA cho TIGU nếu chạy AI local,
4. cài PyTorch CUDA nếu dùng backend AI bằng CUDA.

### Trường hợp D - Dùng Intel hoặc AMD, không có NVIDIA

Bạn vẫn có thể dùng TIGU Desktop cho nhiều tác vụ.

Bạn cần:

- cài driver Intel/AMD mới,
- cài TIGU Desktop,
- chỉ cài PyTorch CUDA nếu bạn thực sự có NVIDIA.

Nếu không có NVIDIA, phần lớn trường hợp bạn sẽ chạy bằng CPU hoặc backend khác.

---

## Cài đặt

## Bước 1. Kiểm tra máy bạn đang dùng GPU nào

Làm bước này trước để biết bạn cần tải driver nào.

### Cách 1: Xem trong Task Manager

1. Nhấn `Ctrl + Shift + Esc` để mở **Task Manager**.
2. Chuyển sang tab **Performance**.
3. Tìm các mục `GPU 0`, `GPU 1`.
4. Ghi lại tên GPU, ví dụ:
   - NVIDIA GeForce RTX 4060
   - Intel Iris Xe Graphics
   - AMD Radeon Graphics

### Cách 2: Xem trong Device Manager

1. Nhấn `Win + X`.
2. Chọn **Device Manager**.
3. Mở mục **Display adapters**.
4. Ghi lại tên card màn hình đang có.

### Cách 3: Nếu là laptop

Bạn có thể thấy cùng lúc:

- Intel + NVIDIA
- Intel + AMD

Đây là bình thường. GPU rời thường là GPU dùng cho AI và workload nặng.

---

## Bước 2. Cài driver GPU

Không nên tải driver từ trang bên thứ ba. Hãy luôn dùng trang chính thức của hãng hoặc trang hỗ trợ của hãng laptop.

### A. Cài driver NVIDIA step by step

**Trang chính thức:**

- https://www.nvidia.com/Download/index.aspx

**Khi nào nên chọn NVIDIA?**

- bạn có card GeForce/RTX/Quadro,
- bạn muốn dùng PyTorch CUDA,
- bạn cần AI local ổn định và hiệu năng cao.

**Step by step:**

1. Mở trang tải driver NVIDIA.
2. Ở mục **Product Type**, chọn đúng loại GPU:
   - GeForce nếu là card phổ thông/gaming,
   - RTX / Quadro / NVIDIA RTX nếu là workstation.
3. Ở mục **Product Series**, chọn đúng series GPU.
4. Ở mục **Product**, chọn đúng model GPU.
5. Ở mục **Operating System**, chọn đúng Windows 10 hoặc Windows 11.
6. Ở mục **Download Type**, chọn:
   - **Studio Driver (SD)** nếu ưu tiên dựng video, AI, sáng tạo nội dung, ổn định,
   - **Game Ready Driver (GRD)** nếu máy chủ yếu chơi game.
7. Nhấn **Search**.
8. Kiểm tra lại tên GPU trên trang kết quả.
9. Nhấn **Download**.
10. Chạy file `.exe` vừa tải.
11. Chọn cài nhanh hoặc cài tùy chỉnh.
12. Nếu muốn cài sạch, chọn **Custom** rồi tick **Clean installation**.
13. Chờ cài xong.
14. Restart máy.
15. Mở PowerShell hoặc CMD, chạy:

```bash
nvidia-smi
```

16. Nếu thấy thông tin GPU và driver, cài đặt đã thành công.

**Use case phù hợp:**

- Máy bàn có RTX 3060/4060/4070 trở lên.
- Laptop có RTX và muốn chạy voice clone/speech-to-text local.
- Người dùng muốn cài PyTorch CUDA cho backend AI.

**Lưu ý:**

- Nếu bạn không biết nên chọn gì, hãy chọn **Studio Driver**.
- Nếu là laptop, driver từ hãng máy có thể ổn định hơn trong vài trường hợp.

---

### B. Cài driver Intel step by step

**Trang chính thức:**

- https://www.intel.com/content/www/us/en/download-center/home.html

**Khi nào nên chọn Intel?**

- máy chỉ có Intel iGPU,
- laptop dùng Intel Iris Xe / UHD / Arc,
- bạn muốn hệ thống ổn định hơn hoặc sửa lỗi hiển thị/video decode.

#### Cách 1 - Dùng Intel Driver & Support Assistant

1. Mở trang Download Center của Intel.
2. Tìm **Intel Driver & Support Assistant**.
3. Tải công cụ này.
4. Cài công cụ.
5. Mở công cụ hoặc cho phép nó quét trong trình duyệt.
6. Intel sẽ tự phát hiện phần cứng.
7. Chọn bản driver được đề xuất.
8. Tải và cài.
9. Restart máy.

#### Cách 2 - Tải thủ công

1. Mở Intel Download Center.
2. Tìm theo tên GPU, ví dụ:
   - Intel Iris Xe Graphics
   - Intel Arc
   - Intel UHD Graphics
3. Chọn đúng kết quả tương ứng.
4. Chọn phiên bản cho Windows đang dùng.
5. Tải file cài đặt.
6. Chạy cài đặt.
7. Restart máy.

**Use case phù hợp:**

- Laptop văn phòng chỉ có Intel iGPU.
- Máy Intel Arc cần cập nhật để tăng tính tương thích.
- Người dùng chỉ dùng TIGU với API online hoặc workflow nhẹ.

**Lưu ý:**

- Nếu là laptop OEM, hãng máy có thể khuyến nghị driver riêng.
- Nếu driver Intel mới gây lỗi, thử quay lại driver từ hãng laptop.

---

### C. Cài driver AMD step by step

**Trang chính thức:**

- https://www.amd.com/en/support

**Khi nào nên chọn AMD?**

- máy có Radeon Graphics hoặc Radeon RX,
- bạn dùng workflow dựng video hoặc xử lý cơ bản,
- bạn không dùng CUDA của NVIDIA.

**Step by step:**

1. Mở trang AMD Support.
2. Tìm theo model GPU hoặc dùng công cụ auto-detect nếu có.
3. Chọn đúng dòng sản phẩm:
   - Radeon RX Series
   - Radeon Graphics
   - Ryzen with Radeon Graphics
4. Chọn đúng hệ điều hành.
5. Tải **AMD Software: Adrenalin Edition** hoặc bản driver phù hợp.
6. Chạy file cài đặt.
7. Làm theo hướng dẫn trên màn hình.
8. Chờ cài xong.
9. Restart máy.

**Use case phù hợp:**

- PC/laptop dùng Radeon.
- Dùng TIGU cho tải video, subtitle, render cơ bản.
- Muốn tối ưu hiển thị, media engine và độ ổn định hệ thống.

**Lưu ý:**

- Nếu mục tiêu chính là PyTorch CUDA thì AMD không phải lựa chọn tương thích trực tiếp.
- Với laptop, driver từ hãng máy đôi khi ổn định hơn.

---

### D. Nếu là laptop, nên tải driver ở đâu?

#### Ưu tiên 1 - Từ hãng laptop

Phù hợp nếu bạn muốn:

- ổn định,
- ít lỗi chuyển GPU,
- ít lỗi sleep/wake,
- ít lỗi màn hình hoặc docking.

Ví dụ: ASUS, Acer, Dell, HP, Lenovo, MSI, Gigabyte, Razer.

#### Ưu tiên 2 - Từ hãng GPU

Phù hợp nếu bạn muốn:

- driver mới hơn,
- sửa lỗi mới,
- hiệu năng AI/cuda tốt hơn,
- hỗ trợ phần mềm mới.

**Quy tắc đơn giản:**

- máy ổn định rồi: có thể giữ driver OEM,
- cần AI / CUDA / hiệu năng mới: cập nhật từ NVIDIA / Intel / AMD.

---

## Bước 3. Cài PyTorch CUDA nếu cần

Phần này dành cho máy **Windows + NVIDIA GPU** nếu bạn dùng backend AI cần GPU tăng tốc.

### Khi nào cần cài?

Bạn nên cài PyTorch CUDA nếu:

- dùng speech-to-text tăng tốc GPU,
- dùng model AI local,
- dùng voice clone/local inference,
- hoặc cần hiệu năng xử lý cao hơn CPU.

### Khi nào không cần cài?

Bạn có thể bỏ qua nếu:

- chỉ dùng TIGU để tải video,
- chỉ dùng API online như OpenAI/Gemini/Claude,
- không chạy AI local,
- máy không có NVIDIA.

### Step by step

1. Đảm bảo bạn đã cài xong **driver NVIDIA**.
2. Cài **Python 3.11.9**.
3. Mở PowerShell hoặc CMD.
4. Kiểm tra đúng version Python bằng lệnh:

```bash
py -3.11 --version
```

Kết quả đúng phải là:

```bash
Python 3.11.9
```

Nếu máy có nhiều bản Python, có thể kiểm tra bằng:

```bash
py -3.11 --version
```

5. Kiểm tra driver NVIDIA bằng lệnh:

```bash
nvidia-smi
```

6. Kiểm tra pip đang dùng đúng Python 3.11:

```bash
py -3.11 -m pip --version
```

7. Nâng cấp pip:

```bash
py -3.11 -m pip install --upgrade pip
```

8. Cài PyTorch CUDA:

```bash
py -3.11 -m pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
```

9. Kiểm tra lại bằng lệnh:

```bash
py -3.11 -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No CUDA device')"
```

10. Nếu kết quả là `True`, PyTorch đã nhận GPU CUDA.

### Use case phù hợp

- Bạn dùng backend AI local trong TIGU.
- Bạn muốn speech-to-text nhanh hơn CPU.
- Bạn muốn chạy voice clone hoặc model lớn bằng GPU.

### Ghi chú quan trọng

- Thường bạn **không cần cài CUDA Toolkit riêng** chỉ để chạy PyTorch bản wheel chính thức.
- Điều quan trọng nhất là **driver NVIDIA đủ mới** và **cài đúng bản PyTorch CUDA**.

---

## Bước 4. Cài TIGU Desktop

### Windows step by step

1. Tải file cài đặt `.exe` từ release.
2. Mở file `TIGU Setup <version>.exe`.
3. Nếu Windows hiện cảnh báo bảo mật, xác nhận mở file nếu bạn tải từ nguồn chính thức.
4. Làm theo hướng dẫn của bộ cài.
5. Chờ cài đặt hoàn tất.
6. Mở TIGU Desktop.
7. Nếu bạn dùng AI local, kiểm tra lại backend/model đã được cài đúng.

### macOS step by step

1. Tải file `.dmg` phù hợp với máy:
   - Apple Silicon: `arm64`
   - Mac Intel: bản non-arm64
2. Mở file `.dmg`.
3. Kéo TIGU Desktop vào thư mục **Applications**.
4. Mở app.
5. Nếu macOS chặn ở lần đầu, vào **Privacy & Security** để cho phép chạy.

---

## Bước 5. Kiểm tra sau khi cài

### Kiểm tra cơ bản

1. Mở TIGU Desktop.
2. Thử import 1 video hoặc 1 file subtitle.
3. Kiểm tra app có mở bình thường không.

### Kiểm tra GPU

- Mở **Task Manager → Performance**.
- Xem GPU có hiển thị đúng tên không.

### Kiểm tra NVIDIA

```bash
nvidia-smi
```

### Kiểm tra PyTorch CUDA

```bash
py -3.11 -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No CUDA device')"
```

### Nếu laptop chạy nhầm iGPU

1. Mở **Windows Settings**.
2. Vào **System → Display → Graphics**.
3. Thêm app TIGU nếu cần.
4. Chọn **Options**.
5. Đặt thành **High performance**.

---

## Use cases phổ biến

### Use case 1 - Chỉ tải video và dịch bằng API online

**Bạn cần:**

- cài TIGU Desktop,
- cập nhật driver nếu muốn ổn định.

**Bạn không cần:**

- PyTorch CUDA,
- GPU NVIDIA bắt buộc.

**Phù hợp với:**

- máy văn phòng,
- laptop chỉ có Intel,
- người dùng không chạy AI local.

### Use case 2 - Dùng speech-to-text local bằng GPU NVIDIA

**Bạn cần:**

1. cài driver NVIDIA,
2. kiểm tra `nvidia-smi`,
3. cài PyTorch CUDA,
4. cài TIGU Desktop.

**Phù hợp với:**

- PC/laptop có RTX,
- người cần tốc độ xử lý nhanh hơn CPU.

### Use case 3 - Làm voice clone local

**Bạn cần:**

- NVIDIA driver mới,
- PyTorch CUDA,
- RAM và VRAM đủ tốt,
- backend/model local tương thích.

**Khuyến nghị:**

- dùng GPU NVIDIA,
- ưu tiên Studio Driver,
- dùng SSD nếu xử lý nhiều file audio/video.

### Use case 4 - Laptop có Intel + NVIDIA nhưng app không dùng GPU rời

**Cách xử lý:**

1. cài driver Intel và NVIDIA,
2. vào **Settings → Display → Graphics**,
3. đặt TIGU thành **High performance**,
4. kiểm tra lại bằng Task Manager hoặc backend AI.

### Use case 5 - Máy AMD hoặc Intel không có NVIDIA

**Bạn vẫn có thể:**

- tải video,
- dịch phụ đề,
- sửa subtitle,
- render cơ bản,
- dùng dịch vụ AI online.

**Bạn nên hiểu rằng:**

- PyTorch CUDA không áp dụng cho trường hợp này,
- một số tác vụ local AI nặng có thể chậm hơn do chạy CPU hoặc backend khác.

### Use case 6 - Người dùng không rành kỹ thuật, muốn cài an toàn nhất

**Lộ trình khuyến nghị:**

1. kiểm tra GPU,
2. cài driver từ hãng laptop hoặc hãng GPU,
3. cài TIGU Desktop,
4. chỉ cài PyTorch CUDA nếu chắc chắn có NVIDIA và thực sự cần AI local.

---

## Bắt đầu nhanh

1. Kiểm tra máy có GPU nào.
2. Cài driver phù hợp.
3. Nếu có NVIDIA và cần AI local, cài PyTorch CUDA.
4. Cài TIGU Desktop.
5. Mở app.
6. Chọn workflow:
   - tải video,
   - tách phụ đề,
   - dịch phụ đề,
   - voice dub,
   - render video.
7. Thiết lập API/model nếu workflow có dùng AI.
8. Chạy xử lý và xuất file.

---

## Workflow gợi ý

### Tải và xử lý video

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

### Chỉ dịch phụ đề

```text
Import file SRT/TXT
→ Chọn ngôn ngữ dịch
→ Chọn model/API
→ Dịch phụ đề
→ Sửa lỗi và cân chỉnh
→ Export SRT/TXT
```

### Lồng tiếng

```text
Import video hoặc phụ đề
→ Dịch phụ đề
→ Phân tích speaker
→ Gán giọng đọc
→ Tạo voice dub
→ Ghép audio vào video
→ Render output
```

---

## Nền tảng hỗ trợ

TIGU Desktop hiện được đóng gói cho:

- macOS Apple Silicon
- macOS Intel
- Windows

---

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

- `.dmg`: dùng để cài lần đầu.
- `.zip`: dùng cho auto-update.
- `latest-mac.yml`: metadata để app kiểm tra phiên bản mới.

### Windows

Các file release Windows thường gồm:

```text
TIGU Setup <version>.exe
TIGU Setup <version>.exe.blockmap
latest.yml
```

Ghi chú:

- `.exe`: file cài đặt app.
- `.blockmap`: hỗ trợ update.
- `latest.yml`: metadata để app kiểm tra phiên bản mới.

---

## Auto-update

TIGU Desktop hỗ trợ tự động kiểm tra và tải bản cập nhật mới.

- Update server: `https://tigu.io.vn/updates/`
- macOS dùng `latest-mac.yml`
- Windows dùng `latest.yml` từ GitHub Releases: `https://github.com/ducson-it/tigu-release/releases`

Người dùng chỉ cần cài app lần đầu. Các bản sau có thể nhận cập nhật nếu release được upload đầy đủ và đúng metadata.

---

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

---

## Ghi chú khi phát hành

- Tăng version trước khi build bản mới.
- Nếu có sửa backend Python hoặc thêm thư viện Python thì cần build lại backend.
- Nếu chỉ sửa giao diện hoặc Electron thì thường không cần build lại backend.
- macOS auto-update bắt buộc cần file `.zip`.
- Windows auto-update cần `.exe`, `.blockmap` và `latest.yml`.
- Sau khi upload release, cần kiểm tra lại metadata trên update server.

---

## Debug

Nếu app gặp lỗi, có thể kiểm tra log tại:

- macOS: `~/tigu-debug.log`
- Windows: `C:\Users\<username>\tigu-debug.log`

DevTools trong app:

- macOS: `Cmd + Shift + I`
- Windows: `Ctrl + Shift + I`



