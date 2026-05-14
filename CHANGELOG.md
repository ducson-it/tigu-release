# Changelog

Tài liệu này ghi lại các thay đổi quan trọng của TIGU Desktop theo từng phiên bản release.

## [1.0.5] - 2026-05-14

### Thêm mới

- Cập nhật nội dung README phục vụ phát hành tool.
- Mô tả đầy đủ các nhóm chức năng chính của TIGU Desktop.
- Bổ sung thông tin file release cho macOS và Windows.
- Bổ sung ghi chú auto-update và dữ liệu người dùng.

### Chức năng nổi bật

- Tải video từ URL, file Excel hoặc toàn bộ kênh.
- Tách phụ đề từ video/audio bằng OCR hoặc AI speech-to-text.
- Dịch phụ đề bằng LLM/API tùy chọn.
- Sửa lỗi chính tả và ngữ pháp phụ đề.
- Kiểm tra độ dài bản dịch so với phụ đề gốc.
- Phân tích speaker nam/nữ và gán giọng đọc.
- Tạo voice dub và render video hoàn chỉnh.
- Xuất tài nguyên để chỉnh sửa tiếp trên CapCut hoặc Premiere.

### Ghi chú phát hành

- macOS cần upload đủ file `.dmg`, `.zip` và `latest-mac.yml`.
- Windows cần upload đủ file installer `.exe`, `.blockmap` và `latest.yml`.
- File `.zip` trên macOS là bắt buộc cho auto-update.

## Quy ước version

| Loại thay đổi | Ví dụ | Cách tăng version |
|---|---|---|
| Fix bug nhỏ | Sửa lỗi render, lỗi UI | `1.0.5` -> `1.0.6` |
| Thêm tính năng | Thêm voice dub, thêm export | `1.0.5` -> `1.1.0` |
| Thay đổi lớn | Đổi cấu trúc dữ liệu, breaking change | `1.0.5` -> `2.0.0` |

## Checklist trước khi release

- [ ] Tăng version trong `package.json`.
- [ ] Build lại backend nếu có sửa Python hoặc dependency Python.
- [ ] Chạy build frontend/Electron.
- [ ] Kiểm tra file output trong thư mục `release/`.
- [ ] Upload đủ file release lên update server.
- [ ] Kiểm tra `latest-mac.yml` hoặc `latest.yml` trên server.
- [ ] Commit source code và tạo git tag theo version.
